# Secure Configuration for NGINX

The goal of this project is to provide the most secure and supported <code>nginx.conf</code> file with support for very latest improvements like:

* NEW : Added support for Post-Quantum Cryptography (PQC) by default in <code>ssl_ecdh_curve</code>, see https://blog.nginx.org/blog/pqc-nginx for more information. The hybrid group sits in its own tuple (<code>X25519MLKEM768/X25519:prime256v1</code>, OpenSSL 3.5 or later): a client that supports it always gets it, even when it lists X25519 first. 
* Post-quantum notes, from the [PQC-Readiness](https://github.com/stylersnico/PQC-Readiness) audit scripts:
  * **OpenSSL 3.5 or later is required** for the default <code>ssl_ecdh_curve</code> line. With OpenSSL 3.0 (Debian 12, Ubuntu 24.04) nginx refuses to start on it: use <code>ssl_ecdh_curve X25519:prime256v1;</code> there, without any post-quantum key exchange.
  * Prefer OpenSSL **3.5.6+ / 3.6.2+**: CVE-2026-2673 makes a group list that uses <code>DEFAULT</code> lose its hybrid tier. The list here is explicit, so keep it that way.
  * CNSA 2.0 levels: a commented <code>SecP384r1MLKEM1024:X25519MLKEM768/secp384r1:X25519:prime256v1</code> line is next to the default one.
  * **Certificates**: from 2027-03-15, Chrome 164+ blocks chains to its root store that have a P-256 key on any CA certificate (root, intermediate or cross-certificate). A P-256 leaf key stays fine, and private CAs are not concerned. Check the chain your CA serves.
  * To check that the hybrid is **enforced** and not only accepted (a client that prefers X25519 must still get <code>X25519MLKEM768</code>): <code>./linux/pqc-check.sh --no-local --probe your.host:443=your.host</code> from PQC-Readiness.
* HTTP2 with ALPN
* Threads AIO
* CHACHA20_POLY1305
* x25519 support
* TLS 1.3 support
* Multiple <code>ssl_ecdh_curve</code> support
* 0-RTT for TLS 1.3, off by default (replayable): see the comment in <code>nginx.conf</code> to enable it per site
* Security headers that keep the stricter ones sent by your backend (CSP, X-Frame-Options, Referrer-Policy)
* Per-IP limits keyed on the /64 for IPv6 clients
* Crowdsec NGINX bouncer (Don't forget to uncomment the line at the beginning for LUA support)
* And much more ...

Results :

* A+ on SSL Labs
* A on Security Headers (.io)

If you want to use a NGINX release that support every of this, you need to use the package **nginx-extras** on Debian 13 that support every feature listed here.
For FreeBSD 15, you will need the package **nginx-full**.

## Security audit

See [SECURITY-AUDIT.md](SECURITY-AUDIT.md): the findings fixed after a review of this configuration, with the attack each one allowed and how the fix was checked.


--------

> :warning: **If you were using custom Nginx and want to go back to nginx-extras package**: Like this one: https://github.com/stylersnico/nginx-openssl-chacha-naxsi
```bash
#stop nginx
systemctl stop nginx

#clean old stuff
rm -rf /usr/local/etc/nginx/
rm /usr/sbin/nginx
rm /etc/nginx/naxsi_core.rules
rm /etc/init.d/nginx && rm /etc/init.d/nginx-debug
rm /lib/systemd/system/nginx.service

#Install Nginx-extras and overwrite all configs
apt -o Dpkg::Options::="--force-confnew" install nginx-extras -y 

#Grab latest nginx.conf file and restart
cd /etc/nginx/
rm nginx.conf && wget https://raw.githubusercontent.com/stylersnico/nginx-secure-config/master/nginx.conf
systemctl restart nginx
```
