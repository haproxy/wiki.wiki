**This page is still in a WIP status**

# Introduction
Domain Name Resolution or DNS is the naming system associating a human readable name to a network address that a computer can reach and the other way around. It actually does more than that, but for this page, this is the most useful information we need to know about DNS.

For example, the human readable name _www.haproxy.org_ resolves to the IP address _51.15.8.218_ (at the time of writing this page).

# History of Domain Name Resolution in HAProxy
* Until version 1.5:

  * Use the DNS resolver provided by the libc at configuration parsing time only

* version 1.6:

  * First asynchronous resolver available at runtime and able to follow-up a server's IP address change. Main use case was for AWS ec2 instances or ELBs getting whose IP address can change over time

* version 1.7:

  * New `init-addr` parameter to "enforce" a server IP address at configuration parsing time (to avoid blocking, errors or latency introduced by non-asynchronous DNS resolver from the libc

* version 1.8:

  * the ability to allow or prevent using the same IP multiple times in a backend
  * the ability to use EDNS and announce a "large" payload size accepted by HAProxy
  * support for SRV records, which can also change a server's weight and port

* version 1.9:

  * read /etc/resolve.conf file and to use name servers available in there

* version 2.2:

  * Parse Additional section provided with SRV responses and use A / AAAA records when useful

# Links
These third party resources provide useful information and use cases about HAProxy and DNS:

- [Consul and HAProxy integration](https://learn.hashicorp.com/tutorials/consul/load-balancing-haproxy) (documentation from 2019)
- [DNS for Service discovery](https://www.haproxy.com/fr/blog/dns-service-discovery-haproxy/) (blog from 2019)
- [How to resolve AWS ALB / NLB in HAProxy](https://www.bantrain.com/how-to-resolve-aws-alb-nlb-dns-in-haproxy/) (blog from 2019)
- [HAProxy and consul with DNS for Service Discovery](https://www.haproxy.com/fr/blog/haproxy-and-consul-with-dns-for-service-discovery/) (blog from 2018)

# Opened issues

## Bugs

[Known bugs in DNS subsystem](https://github.com/haproxy/haproxy/issues?q=is%3Aissue+is%3Aopen+label%3A%22subsystem%3A+dns%22++label%3A%22type%3A+bug%22+)

## Feature requests

[Feature request in DNS subsystem](https://github.com/haproxy/haproxy/issues?q=is%3Aissue+is%3Aopen+label%3A%22subsystem%3A+dns%22++label%3A%22type%3A+feature%22+)

# TODO for this page

- (Consul options related to DNS configuration)[https://www.consul.io/docs/agent/options#dns_config]