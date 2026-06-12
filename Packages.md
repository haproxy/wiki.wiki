# Packages

Various people maintain packages or build recipes for various operating systems and Linux distributions. The list below is not exhaustive and will be completed over time based on submissions. However, it should only reflect initiatives where the actors are willing to follow the life cycle of the branches they package, as there's nothing worse than stopping to provide maintenance fixes to users!

## Community maintained repositories

These repositories are actively maintained by the community and provide up to date packages that follow the HAProxy maintenance cycle.


|  Operating system                      | haproxy version(s) | Maintainer(s)          | package name / links  |
|:--------------------------------------:|:------------------:|------------------------|:----------------------|
| Ubuntu 18+                             | all 2.2 to 3.2     | Vincent Bernat, Apollon Oikonomopoulos, Prach Pongpanich <team+haproxy@tracker.debian.org> | https://haproxy.debian.net/  |
| Debian 11+                              | all 2.2 to 3.2     | Vincent Bernat, Apollon Oikonomopoulos, Prach Pongpanich <team+haproxy@tracker.debian.org> | https://haproxy.debian.net/ |
| Docker (Alpine,Debian,Ubuntu)          | 2.2+             | Dinko Korunic <dinko.korunic@gmail.com>  | https://hub.docker.com/r/haproxytech |
| RHEL/CentOS 8/9 + QuicTLS / AWS-LC  | 1.8+ | Zenetys https://github.com/zenetys/rpm-haproxy | https://packages.zenetys.com/latest/redhat/ |
| performance packages for Debian/Ubuntu/RHEL| 3.2+             | [HAProxy Technologies](https://www.haproxy.com/)   | https://www.haproxy.com/downloads |
| Debian / Ubuntu                        | master dev version | William Lallemand  https://github.com/wlallemand/haproxy-nightly-build/issues| https://software.opensuse.org/download/package?package=haproxy&project=home%3Awlallemand |


## Official distribution repositories

These distributions maintain an HAProxy package. Some could be a few versions behind and you might want to use a community package if you want the latest fixes or features.


|  Operating system                      | haproxy version(s) | Maintainer(s)          | package name / links  |
|:--------------------------------------:|:------------------:|------------------------|:----------------------|
| Ubuntu 20+                             | all 2.0 to 3.2     | Vincent Bernat, Apollon Oikonomopoulos, Prach Pongpanich <team+haproxy@tracker.debian.org> | https://packages.ubuntu.com/ |
| Debian 10+                              | all 1.8 to 3.2     | Vincent Bernat, Apollon Oikonomopoulos, Prach Pongpanich <team+haproxy@tracker.debian.org> | https://packages.debian.org/haproxy |
| Red Hat 7-10                            | 1.5, 1.8, 2.4, 3.0      | Ryan O'Hara <rohara@redhat.com>  | |
| Fedora                                 | 40 : 2.9 - 41 + 42 : 3.0 | Ryan O'Hara <rohara@redhat.com>  | https://packages.fedoraproject.org/pkgs/haproxy/haproxy/ |
| SuSE / OpenSuSE                        | 12 sp5 : 1.6 - 16 : 3.2 | Marcus Rückert <darix@web.de>    | |
| Gentoo                                 | 1.8+               | Christian Ruppert <idl0r@gentoo.org> | https://packages.gentoo.org/packages/net-proxy/haproxy |
| Arch Linux                              | 3.2                | Johannes Löthberg <johannes@kyriasis.com>, Christian Hesse <mail@eworm.de> | https://www.archlinux.org/packages/extra/x86_64/haproxy/ |
| Alpine Linux                           | 3.2                | Natanael Copa <ncopa@alpinelinux.org> | https://pkgs.alpinelinux.org/package/edge/main/x86/haproxy |
| OpenWRT                                | 3.1  | Christian Lachner <gladiac@gmail.com>, Thomas Heil <heil@terminal-consulting.de> | |
| FreeBSD                                | 2.2+             | Dmitry Sivachenko <demon@FreeBSD.org> | |
| Docker (Alpine,Debian)                 | 2.2+             | The Docker Community   | download:https://hub.docker.com/_/haproxy/  <br/>contrib:https://github.com/docker-library/haproxy/ |
