# SSL deployment FAQ

## Common errors

TLS is difficult to configure, before debugging, you must ensure that your configuration is doing what you need and what you want to support. 
Please use one of these tools:

- [Qualys SSL Server test](https://www.ssllabs.com/ssltest) 
- [testssl](https://testssl.sh/)
- [openssl s_client](https://www.openssl.org/docs/manmaster/man1/openssl-s_client.html)

### SSL handshake failure

The "SSL handshake failure" error in your HAProxy logs is a common error that can appear when a client can't achieve the SSL handshake. Most of the time it's because of an incompatibility between the client and the HAProxy frontend configuration. Poorly written bots can do a lot of mess in your logs because of this.

HAProxy provides multiple tools to debug this issue:

Starting with HAProxy **2.5** an [error-log-format](http://docs.haproxy.org/2.5/configuration.html#8.2.5) can be used, this can help you debug the handshake. The `%[ssl_fc_err]` fetch contains the OpenSSL error code and `%[ssl_fc_err_str]` contains the associated string.

Starting with HAProxy **2.8**, the "SSL hanshake failure" error is followed by the OpenSSL error string, example:

    <134>May 12 17:14:04 haproxy[183151]: 127.0.0.1:49346 [12/May/2023:17:14:04.571] frt2/1: SSL handshake failure (error:0A000418:SSL routines::tlsv1 alert unknown ca)


#### No shared cipher

    SSL handshake failure (error:1417A0C1:SSL routines:tls_post_process_client_hello:no shared cipher)

This is the error you can have when the client does not share any ciphers with the HAProxy frontend, this could be because the client only uses old ciphers that are disabled by default with your SSL library. Depending on your SSL library configuration, distribution and build, some ciphers could be disabled. Modern distributions are disabling ciphers using SHA1 or MD5 signatures, or even RSA, DSA en DH keys shorter than 1024 bits. This behaviour could be restored using by tweaking the OpenSSL security level. With HAProxy 3.0 this can be easily done with the [ssl-security-level](http://docs.haproxy.org/3.0/configuration.html#ssl-security-level) keyword in the global section.

Note:

DHE ciphers are disabled by default since HAProxy 2.6, you can re-enable them with the `tune.ssl.default-dh-param` global parameter

#### Unsupported TLS version

    SSL handshake failure (error:14209102:SSL routines:tls_early_post_process_client_hello:unsupported protocol)
    SSL handshake failure (error:1408F10B:SSL routines:ssl3_get_record:wrong version number)

You can get these messages when a client is trying to connect with an old version of TLS or SSL which is not supported by your setup.

Most modern distributions are disabling SSLv3, TLS 1.0 and TLS 1.1, if you want to enable them back, you need to change the OpenSSL security level in openssl.cnf or with [ssl-security-level](http://docs.haproxy.org/3.0/configuration.html#ssl-security-level) (>= haproxy 3.0)

Note:

TLS versions below TLSv1.2 are disabled by default since HAProxy **2.2**, to re-enable them, you need to use the [ssl-min-ver](http://docs.haproxy.org/2.2/configuration.html#ssl-min-ver%20(Bind%20options)) in either the bind line or on the `ssl-default-bind-options` keyword of the global section.

####  Http request

    SSL handshake failure (error:1408F09C:SSL routines:ssl3_get_record:http request)

This is Openssl getting an HTTP clear request on an HTTPS bind.

#### Callback failed

    SSL handshake failure (error:142090EA:SSL routines:tls_early_post_process_client_hello:callback failed)
    
This error happens when the OpenSSL ClienHello callback failed, usually this is because it didn't found a certificate that matches the ServerName provided by the client.



