HAProxy has an experimental ACME feature, available since HAProxy 3.2. It is an alternative to acme.sh.

This tutorial was written for Ubuntu 24.04.

## HAProxy package installation

Please install the packages available on http://haproxy.debian.net, this way you will have an up to date version of HAProxy with the latest fixes.

    root@ubuntu:~# sudo apt-get install --no-install-recommends software-properties-common
    root@ubuntu:~# sudo add-apt-repository ppa:vbernat/haproxy-3.2
    root@ubuntu:~# sudo apt-get install haproxy=3.2.\*
    root@ubuntu:~# sudo apt-get install socat

## Generate your ACME account

Compared to acme.sh, you don't need an extra step to generate an ACME account, it is done automatically the first time HAProxy is started.

An account key file will be generating using the name of the section. For example a section `acme letsencrypt` will generate a `letsencrypt.account.key` file if it doesn't exist, in the crt-base directory. It is also possible to use an existing account key, or specify the path of the account key with the [`account-key`](https://docs.haproxy.org/dev/configuration.html#account-key) directive.

## Generate a placeholder certificate

When using HAProxy 3.3, this step can be skipped, and a certificate must be declared in a crt-store to start without a file. With HAProxy 3.2, it is not possible to start without a certificate already existing in the disk, so a placeholder certificate must be used.

    $ openssl genpkey -algorithm RSA -out example.com.key -pkeyopt rsa_keygen_bits:2048
    $ openssl x509 -new -signkey example.com.key -out example.com.crt -days 0 -subj "/CN=example.com"
    $ cat example.com.key example.com.crt > example.com.pem

This will generate a key pair with a certificate which is expirated at the generation date.

## Configure HAProxy for http-01

Configuring HAProxy for http-01 is done in 2 steps.

First you need to configure an acme section:

    acme LE1
       directory https://acme-staging-v02.api.letsencrypt.org/directory
       contact john.doe@example.com
       map virt@acme

The [`directory`](https://docs.haproxy.org/dev/configuration.html#12.8-directory) URL is the one of the ACME CA, you will need to remove "staging" once everything seems to work correctly.
The [`contact`](https://docs.haproxy.org/dev/configuration.html#12.8-contact) is your email which is linked to your ACME account.
The [`map`](https://docs.haproxy.org/dev/configuration.html#12.8-map) is the name of a map which will be used to store the challenge entries and validate them in the frontend.
By default this will generate RSA2048 certificates, but lot of options can be changed, refer to the [ACME section](https://docs.haproxy.org/dev/configuration.html#12.8) documentation.

Second, the frontend must be configured to validate the http-01 challenge and to use the generated certificate:

    crt-store
        load crt "foo.example.com.pem" acme LE1 domains "example.com,foo.example.com"

    frontend in
        bind *:80
        bind *:443 ssl
        http-request return status 200 content-type text/plain lf-string "%[path,field(-1,/)].%[path,field(-1,/),map(virt@acme)]\n" if { path_beg '/.well-known/acme-challenge/' }
        ssl-f-use crt "foo.example.com.pem"


## Generate a certificate

Nothing is supposed to be started manually, HAProxy is guessing itself when to renew a certificate when it will expire soon.

However it can be started manually using the CLI:

     # echo "@1 acme renew foo.example.com.pem" | socat /var/run/haproxy-master.sock


## Saving the certificates on the disk

HAProxy does not save anything on the disk, so reloading HAProxy will request a certificate again, which can be a problem because of the rate limiting of the ACME CA.

It is recommended to save the certificates and keys on the disk. It can be done manually over the CLI:

    # echo "@1 dump ssl cert foo.example.com.pem" | socat /var/run/haproxy-master.sock > /etc/haproxy/certs/foo.example.com.pem

But an automated method is preferred. It is recommended to save the certificates at stop and reload using the [haproxy-dump-certs](https://git.haproxy.org/?p=haproxy.git;a=blob;f=admin/cli/haproxy-dump-certs) script provided in the source.

```
# /usr/sbin/haproxy-dump-certs --help
Usage:
 /usr/sbin/haproxy-dump-certs [options]* [cert]*

 Dump certificates from the HAProxy stats or master socket to the filesystem
 Require socat and openssl
 EXPERIMENTAL script, backup your files!
 The script will move your previous files to FILE.old.unixtimestamp (ex: foo.com.pem.old.1759044998)

Options:
  -S, --master-socket <path>   Use the master socket at <path> (default: /var/run/haproxy-master.sock)
  -s, --socket <path>          Use the stats socket at <path>
  -p, --path <path>            Specifiy a base path for relative files (default: /etc/haproxy/)
  -n, --dry-run                Read certificates on the socket but don't dump them
  -d, --debug                  Debug mode, set -x
  -v, --verbose                Verbose mode
  -h, --help                   This help
  --                           End of options

Examples:
  /usr/sbin/haproxy-dump-certs -v -p /etc/haproxy/ -S /var/run/haproxy-master.sock
  /usr/sbin/haproxy-dump-certs -v -p /etc/haproxy/ -S /var/run/haproxy-master.sock bar.com.rsa.pem
  /usr/sbin/haproxy-dump-certs -v -p /etc/haproxy/ -S /var/run/haproxy-master.sock -- foo.com.ecdsa.pem bar.com.rsa.pem
```


When using systemd,the haproxy.service could be modified with:

    ExecStop=/usr/sbin/haproxy-dump-certs
    ExecReload=/usr/sbin/haproxy-dump-certs


A complete haproxy.service could look this way:

```
# systemctl edit --full haproxy
[Unit]
Description=HAProxy Load Balancer
Documentation=man:haproxy(1)
Documentation=file:/usr/share/doc/haproxy/configuration.txt.gz
After=network-online.target rsyslog.service
Wants=network-online.target

[Service]
EnvironmentFile=-/etc/default/haproxy
EnvironmentFile=-/etc/sysconfig/haproxy
Environment="CONFIG=/etc/haproxy/haproxy.cfg" "PIDFILE=/run/haproxy.pid" "EXTRAOPTS=-S /run/haproxy-master.sock"
ExecStart=/usr/sbin/haproxy -Ws -f $CONFIG -p $PIDFILE $EXTRAOPTS
ExecStop=/usr/sbin/haproxy-dump-certs
ExecReload=/usr/sbin/haproxy-dump-certs
ExecReload=/usr/sbin/haproxy-reload
KillMode=mixed
Restart=always
Type=notify

[Install]
WantedBy=multi-user.target
```











