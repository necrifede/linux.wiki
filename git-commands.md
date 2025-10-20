```shell
$ openssl s_client -connect gitlab.eldis.local:443
# Copy everything between (including)
-----BEGIN CERTIFICATE-----
...   
-----END CERTIFICATE-----

# add certificate here at the end
$ sudo vim /etc/ssl/certs/ca-certificates.crt
$ git config --global http.sslbackend openssl
$ git config --global http.sslcainfo /etc/ssl/certs/ca-certificates.crt
$ git clone <your repo>
```