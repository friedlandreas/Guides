Bisher hat man bei einem nginx http2 mittels

```console
listen 443 ssl http2;
listen [::]:443 ssl http2;
```

aktiviert.

Das ist seit nginx 1.25.1 deprecated und man erhält die Meldung

```console
[warn] ... the "listen ... http2" directive is deprecated, use the "http2" directive instead in /etc/nginx/sites-enabled/...
```

Korrekt macht man das jetzt so:

```console
listen 443 ssl;
listen [::]:443 ssl;
http2 on;
```

uns schon passts wieder :-)
