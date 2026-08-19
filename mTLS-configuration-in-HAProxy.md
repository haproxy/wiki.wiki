# mTLS configuration in HAProxy

Mutual TLS (mTLS) is a mode of TLS where, in addition to the server proving
its identity to the client (regular TLS), the client also proves its
identity to the server by presenting an X.509 certificate. This page covers
**frontend mTLS**: HAProxy acting as the TLS server and requesting a
certificate from the connecting client.

## Requesting a client certificate

The minimal configuration to request and verify a client certificate on a
`bind` line requires a server certificate (`crt`), a set of trusted CAs
(`ca-file`) and the `verify` keyword:

```
frontend fe_mtls
    bind :443 ssl crt /etc/haproxy/certs/server.pem ca-file /etc/haproxy/certs/ca.crt verify required
```

- `crt <file>`: the certificate (and key) HAProxy presents to the client, as
  for any TLS listener.
- `ca-file <file>`: PEM file (or directory of PEM/CRT/CER files) containing
  the CA certificate(s) used to verify the certificate presented by the
  client. It is also used to build the list of "acceptable CA names" sent to
  the client in the `CertificateRequest` message.
- `verify [none|optional|required]`:
  - `none` (default): no certificate is requested.
  - `optional`: a certificate is requested but the handshake still succeeds
    if the client doesn't send one; if it does send one, it is verified.
  - `required`: a certificate is requested and the handshake is aborted if
    the client does not provide one.

  With `optional` or `required`, once a certificate is received it is
  verified against `ca-file` (and optionally `crl-file`). **A verification
  failure always aborts the handshake**, unless the specific error is
  explicitly ignored (see `ca-ignore-err` / `crt-ignore-err` below). In
  other words, `verify optional` does not mean "accept any certificate": it
  only means a *missing* certificate is tolerated, not an *invalid* one.
  With `none`, no certificate is requested and none of this verification
  logic runs at all: `ca-file`/`crl-file` are never consulted for that
  connection, so even a garbage or expired certificate would go
  unchecked in the (non-compliant) case a client sent one anyway.

**This alone is not a secure mTLS setup.** `verify required` only proves
the client holds *a* certificate signed by `ca-file` — it doesn't tell you
*which* client connected, and nothing stops this same block from being
reused later on a listener where `verify` was relaxed to `optional`. The
application (or an `http-request` rule) should still confirm a certificate
was actually used on the connection with `ssl_c_used`, and inspect its
identity (DN, SAN, fingerprint, ...) before granting access, as described
in [Inspecting the client certificate](#inspecting-the-client-certificate)
below.

## Revocation: `crl-file`

To reject clients whose certificate has been revoked, add a CRL:

```
    bind :443 ssl crt server.pem ca-file ca.crt crl-file ca.crl verify required
```

`crl-file` designates a PEM file containing certificate revocation lists. You
need to provide a CRL for every CA in your chain that can revoke
certificates (root and intermediates), otherwise revocation for those levels
won't be checked.

## Doing certificate validation at the application level

Sometimes you don't want a hard TLS-level failure on every certificate
problem (expired, revoked, ...) but instead want to let the request through
and let the application decide what to do (e.g. return a nice error page
instead of a bare TCP reset). This is done with `ca-ignore-err`/
`crt-ignore-err`:

- `crt-ignore-err <errors>`: comma-separated list of OpenSSL `X509_V_ERR_*`
  error IDs (or `all`) to ignore at depth 0 (the client certificate itself).
- `ca-ignore-err <errors>`: same thing but for errors happening at depth > 0
  (errors on the CA chain).

Using the constant names rather than numeric IDs is recommended since the
numeric values can change between OpenSSL versions.

### Restricting access based on the verification result

`verify optional` is used here to also allow a client with no certificate
at all to connect and get a proper HTML error page: it lets the handshake
succeed without a certificate, and the application then detects that case
at the HTTP layer with `ssl_c_used == 0`.

```
frontend fe_mtls
    bind :443 ssl crt common.pem ca-file ca-auth.crt verify optional \
         crt-ignore-err X509_V_ERR_CERT_REVOKED,X509_V_ERR_CERT_HAS_EXPIRED \
         crl-file crl-auth.pem

    http-response add-header X-SSL-Client-Verify %[ssl_c_verify,x509_v_err_str]

    acl cert_present  ssl_c_used
    acl cert_expired  ssl_c_verify,x509_v_err_str -m str X509_V_ERR_CERT_HAS_EXPIRED
    acl cert_revoked  ssl_c_verify,x509_v_err_str -m str X509_V_ERR_CERT_REVOKED
    acl cert_ok       ssl_c_verify,x509_v_err_str -m str X509_V_OK

    http-request deny status 401 content-type text/html file /etc/haproxy/errors/cert-missing.html unless cert_present
    http-request deny status 403 content-type text/html file /etc/haproxy/errors/cert-expired.html if cert_expired
    http-request deny status 403 content-type text/html file /etc/haproxy/errors/cert-revoked.html if cert_revoked
    http-request deny status 403 content-type text/html file /etc/haproxy/errors/cert-invalid.html unless cert_ok
```

Here the handshake always succeeds (as long as the client presents *some*
certificate, expired or revoked ones included), and it's the application (or
these `http-request deny ... file <path>` rules) which decides what to do
based on `ssl_c_verify`, serving a distinct static error page per case
(`cert-missing.html`, `cert-expired.html`, `cert-revoked.html`, and a
catch-all `cert-invalid.html` for any other verification error).

Note the `cert_present` (`ssl_c_used`) check on the first rule: with
`verify optional`, a client that sends **no** certificate at all also gets
`ssl_c_verify == X509_V_OK` (there was nothing to fail verification on), so
`cert_ok` alone would incorrectly let anonymous clients through. **Any
config that inspects `ssl_c_verify`, `ssl_c_s_dn`, `ssl_c_san`, etc. under
`verify optional` should always test `ssl_c_used` first.**

### Ignoring CA expiration and using the client verification result only

`ssl_c_verify` reports a single verification result for the whole chain.
If part of the CA is expired, it would return an error even if the client
certificate is okay. It's possible to completely ignore CA expiration and
only look at the client certificate's own verification result with the
following configuration.

```
frontend fe_mtls
    bind :443 ssl crt common.pem ca-file ca-auth.crt verify optional \
         ca-ignore-err all crt-ignore-err all \
         crl-file crl-auth.pem

    http-response add-header X-SSL-Client-Err %[ssl_c_err,x509_v_err_str]

    acl cert_present  ssl_c_used
    acl cert_expired  ssl_c_err,x509_v_err_str -m str X509_V_ERR_CERT_HAS_EXPIRED
    acl cert_revoked  ssl_c_err,x509_v_err_str -m str X509_V_ERR_CERT_REVOKED
    acl cert_ok       ssl_c_err,x509_v_err_str -m str X509_V_OK

    http-request deny status 401 content-type text/html file /etc/haproxy/errors/cert-missing.html unless cert_present
    http-request deny status 403 content-type text/html file /etc/haproxy/errors/cert-expired.html if cert_expired
    http-request deny status 403 content-type text/html file /etc/haproxy/errors/cert-revoked.html if cert_revoked
    http-request deny status 403 content-type text/html file /etc/haproxy/errors/cert-invalid.html unless cert_ok
```

Only `ssl_c_verify` was swapped for `ssl_c_err` throughout — same ACL names,
same `http-request deny` rules. Against the same valid/expired/revoked/missing
certificates, this produces the same `200`/`403`/`403`/`401` outcomes, and the
`cert_present` (`ssl_c_used`) guard remains just as necessary: a missing
certificate still leaves `ssl_c_err` at `X509_V_OK`, since there was nothing
at depth 0 to fail on.

## Inspecting the client certificate

Once a client certificate has been accepted (or even just presented, with
`verify optional`), HAProxy exposes a number of sample fetches to inspect it.
The most useful ones:

| Fetch | Description |
|---|---|
| [`ssl_c_used`](http://docs.haproxy.org/dev/configuration.html#ssl_c_used) | true if the current SSL session uses a client certificate (works across session resumption). |
| [`ssl_fc_has_crt`](http://docs.haproxy.org/dev/configuration.html#ssl_fc_has_crt) | true if a client certificate was presented on *this* connection (useful right after the handshake, before resumption is possible). |
| [`ssl_c_verify`](http://docs.haproxy.org/dev/configuration.html#ssl_c_verify) | verification error ID at depth 0, or 0 (`X509_V_OK`) if valid. Pair with the [`x509_v_err_str`](http://docs.haproxy.org/dev/configuration.html#x509_v_err_str) converter to get a readable name. |
| [`ssl_c_err`](http://docs.haproxy.org/dev/configuration.html#ssl_c_err) / [`ssl_c_ca_err`](http://docs.haproxy.org/dev/configuration.html#ssl_c_ca_err) / [`ssl_c_ca_err_depth`](http://docs.haproxy.org/dev/configuration.html#ssl_c_ca_err_depth) | first error at depth 0 / depth > 0, and the depth of that CA error. |
| [`ssl_c_s_dn([entry[,occ[,format]]])`](http://docs.haproxy.org/dev/configuration.html#ssl_c_s_dn) | subject DN of the client certificate, e.g. `ssl_c_s_dn(CN)`. |
| [`ssl_c_i_dn([entry[,occ[,format]]])`](http://docs.haproxy.org/dev/configuration.html#ssl_c_i_dn) | issuer DN. |
| [`ssl_c_r_dn([entry[,occ[,format]]])`](http://docs.haproxy.org/dev/configuration.html#ssl_c_r_dn) | DN of the root CA (only once the chain has been successfully validated against `ca-file`). |
| [`ssl_c_san`](http://docs.haproxy.org/dev/configuration.html#ssl_c_san) | comma-separated Subject Alternative Names. |
| [`ssl_c_serial`](http://docs.haproxy.org/dev/configuration.html#ssl_c_serial) / [`ssl_c_sha1`](http://docs.haproxy.org/dev/configuration.html#ssl_c_sha1) / [`ssl_c_der`](http://docs.haproxy.org/dev/configuration.html#ssl_c_der) | serial number, SHA-1 fingerprint, or raw DER of the certificate (binary; use the `hex` converter to forward them in a header). |
| [`ssl_c_notbefore`](http://docs.haproxy.org/dev/configuration.html#ssl_c_notbefore) / [`ssl_c_notafter`](http://docs.haproxy.org/dev/configuration.html#ssl_c_notafter) | validity dates. |
| [`ssl_c_policies([oid])`](http://docs.haproxy.org/dev/configuration.html#ssl_c_policies) | certificate policy OIDs (X509v3 "Certificate Policies" extension); with an OID argument it's a simple presence test, handy with `-m found`. Requires OpenSSL >= 1.1.1, not supported by wolfSSL, available since HAProxy 3.5. |

A common pattern is to forward the identity of the client to the backend
application as headers, so the application doesn't need to parse
certificates itself:

```
    acl cert_present ssl_c_used

    http-request set-header X-SSL-Client-DN      %{+Q}[ssl_c_s_dn]      if cert_present
    http-request set-header X-SSL-Client-CN      %{+Q}[ssl_c_s_dn(CN)]  if cert_present
    http-request set-header X-SSL-Client-SHA1    %[ssl_c_sha1,hex]      if cert_present
    http-request set-header X-SSL-Client-SAN     %[ssl_c_san]           if cert_present
    http-request set-header X-SSL-Client-Verify  %[ssl_c_verify,x509_v_err_str] if cert_present
```

The `cert_present` (`ssl_c_used`) guard matters even with `verify required`
on the `bind` line: it still evaluates to true for every request on that
listener, but keeping it explicit protects the rule if the `verify` mode is
ever relaxed to `optional`, or if the same header-setting rules get reused
on another listener. **Never forward these headers unconditionally on a
listener that also accepts plain, non-mTLS or unauthenticated traffic**
(e.g. from the Internet) unless you strip any client-supplied header with
the same name first, otherwise a client could simply set `X-SSL-Client-DN`
itself.

## Restricting access based on the certificate identity

Since the DN, SAN or fingerprint are just regular string/binary fetches,
they can be used directly in ACLs to authorize (or reject) specific clients:

```
    acl valid_client    ssl_c_used ssl_c_verify,x509_v_err_str -m str X509_V_OK
    acl known_cn        ssl_c_s_dn(CN) -m str app1.internal app2.internal
    acl trusted_sha1    ssl_c_sha1,hex -m str -f /etc/haproxy/trusted-fingerprints.lst

    http-request deny unless valid_client known_cn trusted_sha1
```

Note that the [`hex`](http://docs.haproxy.org/dev/configuration.html#hex)
converter renders **uppercase** hex digits (e.g. `D9C3BAE3...`), so
`/etc/haproxy/trusted-fingerprints.lst` must list fingerprints in
uppercase too — `-m str` is case-sensitive by default, so a lowercase
fingerprint in the file will simply never match.

## Multiple CAs / per-hostname client-auth policy (`crt-list`)

When several client populations must be authenticated against different CAs
depending on the SNI (multi-tenant setups), per-line SSL options can be
declared in a `crt-list` instead of a single `bind` line. `ca-file`,
`ca-verify-file`, `crl-file` and `verify` (among others) can all be
overridden per certificate/SNI entry:

```
# crt-list.txt
server.pem [ca-file tenantA-ca.crt verify required] tenantA.example.com
server.pem [ca-file tenantB-ca.crt verify required] tenantB.example.com
```

```
    bind :443 ssl crt-list crt-list.txt strict-sni
```

Any option not specified on a `crt-list` line falls back to the one
inherited from the `bind` line.

## Not sending CA names to the client (`no-ca-names` / `ca-verify-file`)

By default, the CA names loaded from `ca-file` are advertised to the client
in the `CertificateRequest` message, which some clients use to auto-select a
matching certificate. If you don't want to reveal your CA list (or it is too
large / would leak information), split trust anchors between:

- `ca-file`: intermediate CA(s), whose names are announced (unless disabled).
- `ca-verify-file`: root CA(s) used only to close the trust chain, never
  announced.

and add `no-ca-names` to stop announcing the names from `ca-file` too:

```
    bind :443 ssl crt server.pem ca-verify-file root-ca.crt ca-file intermediate-ca.crt \
         no-ca-names verify required
```

## Rotating CA/CRL files without a reload

CA and CRL files can be updated at runtime over the stats socket, which is
particularly useful for mTLS since CRLs and intermediate CAs tend to be
rotated regularly. This uses the same transaction model (`new`/`set`/`add`/
`commit`/`abort`) as certificate updates:

```
# Create a brand new CA file and use it in a crt-list right away
echo "new ssl ca-file cafile.pem" | socat /var/run/haproxy.sock -
echo -e "set ssl ca-file cafile.pem <<\n$(cat rootCA.crt)\n" | socat /var/run/haproxy.sock -
echo "commit ssl ca-file cafile.pem" | socat /var/run/haproxy.sock -

# Update an existing CA file in place, adding a certificate individually
echo -e "add ssl ca-file cafile.pem <<\n$(cat new-intermediate.crt)\n" | socat /var/run/haproxy.sock -
echo "commit ssl ca-file cafile.pem" | socat /var/run/haproxy.sock -

# Same lifecycle for CRLs
echo -e "set ssl crl-file crlfile.pem <<\n$(cat rootCRL.pem)\n" | socat /var/run/haproxy.sock -
echo "commit ssl crl-file crlfile.pem" | socat /var/run/haproxy.sock -
```

`show ssl ca-file` / `show ssl crl-file` display the current state
(`Used`/`Unused`) of a file, and `del ssl ca-file` / `del ssl crl-file`
remove one that's no longer referenced by any `crt-list`. See the
[Management Guide](http://docs.haproxy.org/dev/management.html#9.3) for the
full command list.

## Debugging certificate verification failures

### 1. Check dates and clocks first

Before touching any HAProxy setting, rule out the simplest and most common
cause of an unexpected verification failure: dates. X.509 verification
compares each certificate's `notBefore`/`notAfter` window against the
current time on the machine running HAProxy — and any certificate in the
chain being out of that window fails the same way, whether it's the root
CA in `ca-file`, an intermediate, or the client's own leaf certificate.

- Check the host's clock and NTP sync, not just the certificates — a
  correct certificate is still rejected as expired or not-yet-valid if the
  server's clock has drifted:
  ```
  date -u
  timedatectl status        # or: chronyc tracking / ntpq -p
  ```
- Check the validity window of **every** certificate involved, not just
  the client's leaf — the root and any intermediate CA in `ca-file` expire
  too, and that's easy to overlook since attention usually goes to the
  client certificate first:
  ```
  openssl x509 -in root-ca.crt        -noout -dates
  openssl x509 -in intermediate-ca.crt -noout -dates
  openssl x509 -in leaf.pem           -noout -dates
  ```

### 2. Get the exact error: `error-log-format`, `ssl_c_err`, `ssl_c_ca_err`, and depth

If dates check out and the handshake still fails, the next step is finding
*which* certificate in the chain is rejected and *why*. A certificate
rejected outright (no `ca-ignore-err`/`crt-ignore-err` at all) never
reaches an HTTP request, so logging needs to happen at the connection
level rather than through anything request-based. `error-log-format` in
the frontend does this: it logs connection errors, including SSL handshake
failures, independently of whether a request was ever produced:

```
frontend fe_mtls
    bind :443 ssl crt server.pem ca-file ca.crt verify required
    error-log-format "ssl_c_err=%[ssl_c_err,x509_v_err_str] ssl_c_ca_err=%[ssl_c_ca_err,x509_v_err_str] ssl_c_ca_err_depth=%[ssl_c_ca_err_depth]"
```

`ssl_c_err`, `ssl_c_ca_err` and `ssl_c_ca_err_depth` split the single
verification result by **depth** in the certificate chain — depth 0 is the
leaf certificate itself, depth 1 is whatever issued it, depth 2 is that
issuer's own issuer, and so on up to the trust anchor in `ca-file`:

- `ssl_c_err`: the first error found at depth 0 (the leaf), or `X509_V_OK`.
- `ssl_c_ca_err`: the first error found at any depth > 0 (somewhere in the
  CA chain), or `X509_V_OK`.
- `ssl_c_ca_err_depth`: which depth that error was found at (`0` when
  `ssl_c_ca_err` found nothing).

Both fetches return a numerical OpenSSL error code (an integer). The
`x509_v_err_str` converter used above turns that number into its
`X509_V_ERR_*` constant name instead, which is what makes the log line
readable — the full list of codes it can resolve to is documented in
OpenSSL's own manual:
[X509_STORE_CTX_get_error() — ERROR CODES](https://www.openssl.org/docs/manmaster/man3/X509_STORE_CTX_get_error.html#ERROR-CODES).
Three of them come up the most in practice:

- **`X509_V_ERR_CERT_HAS_EXPIRED`**: the certificate at the reported depth
  is past its `notAfter` date — go back to step 1 and check that
  certificate's dates (and the clock) specifically.
- **`X509_V_ERR_UNABLE_TO_GET_ISSUER_CERT`**: OpenSSL could not find the
  issuer certificate for the one at the reported depth — typically because
  `ca-file` is missing an intermediate, or holds only a lone intermediate
  with no path up to a self-signed root.
- **`X509_V_ERR_UNABLE_TO_VERIFY_LEAF_SIGNATURE`**: OpenSSL couldn't
  verify a signature somewhere in the chain because the chain itself
  couldn't be fully built up to a trusted root. This one is often a
  *symptom* rather than the real cause — it can mask an expired or missing
  certificate higher up the chain that never got checked because
  verification failed structurally before reaching it.

A few example log lines and what they mean:

**Root CA expired** — a leaf signed directly by an expired, self-signed
root that is the sole `ca-file` entry (a plain 2-certificate chain, root
at depth 1):
```
ssl_c_err=X509_V_OK ssl_c_ca_err=X509_V_ERR_CERT_HAS_EXPIRED ssl_c_ca_err_depth=1
```
`ssl_c_err=X509_V_OK` clears the leaf itself, and `ssl_c_ca_err_depth=1`
points straight at the certificate one level up — the root in `ca-file` —
confirming it's the CA, not the client's own certificate, that's expired.

**Client's own certificate expired** — same shape, but this time the leaf
itself is past its `notAfter` date and the root is fine:
```
ssl_c_err=X509_V_ERR_CERT_HAS_EXPIRED ssl_c_ca_err=X509_V_OK ssl_c_ca_err_depth=0
```
The error moves to `ssl_c_err` (depth 0) and `ssl_c_ca_err_depth` reads
`0`, i.e. "no depth > 0 error" — the problem is the client's certificate,
not the CA.

**Client's certificate revoked** (`crl-file` configured, matching CRL
entry for that serial):
```
ssl_c_err=X509_V_ERR_CERT_REVOKED ssl_c_ca_err=X509_V_OK ssl_c_ca_err_depth=0
```
Same shape as an expired leaf — depth 0, `ssl_c_ca_err_depth=0` — only the
error name differs. Note that CRL matching is by certificate **serial
number** (plus issuer): if a CA's tooling ever reuses a serial number
across two different certificates, revoking one revokes both, even though
only one was actually meant to be revoked.

**A currently-valid intermediate sent by the client, under an expired
root** (3-certificate chain) — the masking case mentioned above:
```
ssl_c_err=X509_V_ERR_UNABLE_TO_GET_ISSUER_CERT_LOCALLY ssl_c_ca_err=X509_V_OK ssl_c_ca_err_depth=0
```
Neither field mentions expiry, and `ssl_c_ca_err` reports no depth > 0
error at all, even though the root is still genuinely expired: OpenSSL's
chain builder gave up on a structural problem before it ever got far
enough to check the root's dates.

**The same expired root, but this time the valid intermediate is itself
placed in `ca-file`** (instead of being sent by the client, who now sends
only the leaf) — depth 0 is the leaf, depth 1 is the intermediate, depth 2
is the root:
```
ssl_c_err=X509_V_OK ssl_c_ca_err=X509_V_ERR_CERT_HAS_EXPIRED ssl_c_ca_err_depth=2
```
This is the clean result the previous case failed to produce: with the
full chain already sitting in `ca-file`, OpenSSL walks it all the way to
depth 2 and correctly reports the root's expiry there. In other words, the
masking above isn't caused by "an intermediate being involved" as such —
it's specifically caused by the intermediate being supplied by the
*client* rather than already present in `ca-file`. When practical,
loading the full chain into `ca-file` yourself (root and intermediates)
gets you a far more legible error than relying on whatever chain the
client happens to send.

## Common pitfalls

- **`verify optional` does not mean "accept invalid certificates"**: it only
  allows the handshake to proceed *without* a certificate. Any certificate
  that *is* presented is still fully validated unless you explicitly ignore
  the error with `crt-ignore-err`/`ca-ignore-err` (see above).
- **Always test `ssl_c_used` before trusting other `ssl_c_*` fetches**: with
  `verify optional` (or when reusing the same rules on a listener without
  `verify required`), a connection with no client certificate at all still
  yields `ssl_c_verify == X509_V_OK` and empty-but-defined-looking DN/SAN
  fetches. Any ACL or header built from `ssl_c_verify`, `ssl_c_s_dn`,
  `ssl_c_i_dn`, `ssl_c_san`, `ssl_c_serial`, etc. should be gated on
  `ssl_c_used` (or `ssl_fc_has_crt`) first, otherwise an anonymous client can
  be mistaken for a verified one.
- **Forgetting the CRL for intermediate CAs**: `crl-file` only affects the
  certificates whose issuer's CRL is present in the file; if only the root
  CA's CRL is loaded, a revoked certificate issued by an intermediate CA
  will not be caught.
- **`@system-ca` on a `bind` line**: it is technically accepted as a value
  for `ca-file`, but it means any client certificate signed by *any* CA
  trusted by the underlying OS will be accepted — almost never what you
  want for mTLS, it defeats the purpose of restricting to your own CA.
- **`no-ca-names` without `ca-verify-file`**: if you stop announcing the
  `ca-file` CA names but don't provide `ca-verify-file` for the root, some
  clients that rely on CA name hints to pick a certificate may fail to
  present one at all.

