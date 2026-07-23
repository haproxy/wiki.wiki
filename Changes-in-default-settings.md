# Principles

Contrary to the breaking changes, the changes in default settings cannot emit upfront warnings. Yet they might be noticeable for some users, although others not relying on default settings will not notice them. Among those ones are for example enablement of threads by default in 2.0, ALPN advertising HTTP/2 support in 2.8 or enablement of QUIC pacing by default in 3.2.

There are less rules for changing a default option, but usually we'll avoid them between non-LTS and the following LTS for features that are considered as highly used. Changes in experimental features however can happen anywhere.

# Completed changes

The changes are listed here in reverse chronological order, by version, description and possible impacts.

* 3.3: Automatic SNI selection for HTTPS connections
Automatic SNI selection was added and enabled by default for HTTPS outgoing connections, regular ones and health-checks ones. "sni-auto" and "no-sni-auto" server options were added to help to configure this feature for regular connections, And "check-sni-auto" and "no-check-sni-auto" options from health-check connections. When enabled, the Host header value, if found, is used, otherwise the SNI is not set. It is equivalent to set "sni" expression to "req.hdr(host),field(1,:)" on the server line. In some cases, it may interfere with "verifyhost" option because the SNI is now automatically added while it was not set by default on older versions. "verifyhost" option remain unchanged. It is used only if no SNI was defined. To restore the old behavior, "no-sni-auto" options must be set.

* 3.3: "option abortonclose" enabled by default
This option is now enabled by default in HTTP backends and for SSL listeners. This means that HTTP requests which arrive on a closed connection will be rejected by default and that TLS handshakes coming over a closed connections will no longer lead to expensive computation nor a response. The purpose is to normalize what all users who are aware of the option are already doing. See the discussion on https://github.com/orgs/haproxy/discussions/3146 and on the mailing list (look for abortonclose). This may affect some legacy environments with HTTP/1.0 health checks or monitoring scripts, as well as TLS health checks performed with an immediate shutdown. In this case, adding an explicit "no option abortonclose" in the affected section (or in the defaults section it inherits from) will revert to the old behavior.

* 3.3: "random" becomes the default load balancing algorithm.
When "balance" is not set, now "random" will be used instead of "roundrobin", as it was found to consume less CPU and provide a better distribution in heterogenous server farms. In fact it adapts better to changing conditions (see https://github.com/orgs/haproxy/discussions/3042 for more details). The possible impacts for users is a change in distribution when LB is used to assign new users for long sessions, as well as unpredictable server sequences (impacts regtests). Such specific use cases simply need to explicitly specify "balance roundrobin".

* 3.3: thread-groups enabled by default on Linux.
Thread groups are now enabled by default on Linux, and the groups are composed by analysing the CPU topology that is exposed under `/sys`. It results in optimal adjustments, but on NUMA systems it may result in doubling (or more) the number of threads, possibly resulting in a higher memory usage. Users with many listeners might observe an increase of file descriptor usage since by default, listeners create one listening socket per thread group.

* 3.2: queues, roundrobin and leastconn are thread-group aware.
If thread groups are enabled (which is not the case by default), then these mechanisms mark a preference for working in priority with threads of the same group. For roundrobin it means having multiple RR trees (one per group), so dependin on where a request arrives, it might not necessarily use the "next" server if lands on a different thread group than the previous one. For leastconn and queue, other groups are still consulted but less frequently. In practice it is invisible and results in a much CPU contention, but acute observers could possibly prove that there is a slight difference.