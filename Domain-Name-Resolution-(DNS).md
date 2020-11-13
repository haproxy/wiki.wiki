This page is still in a WIP status

# Introduction
Domain Name Resolution or DNS is the naming system associating a human readable name to a network address that a computer can reach and the other way around. It actually does more than that, but for this page, this is the most useful information we need to know about DNS.

For example, the human readable name _www.haproxy.org_ resolves to the IP address _51.15.8.218_.

# History of Domain Name Resolution in HAProxy
* Until version 1.5, HAProxy used the libc DNS resolver at configuration parsing time only