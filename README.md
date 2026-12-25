# Wildcard SSL with acme.sh (Manual DNS)

Issue and install a wildcard SSL certificate manually using `acme.sh`.

> **Note:** Manual DNS mode does **not** support automatic renewal. You will need to repeat the TXT record verification every ~60–90 days (or switch to your DNS provider's API for auto-renewal).

## 1. Install `acme.sh`
```bash
curl https://get.acme.sh | sh -s email=your@email.com
source ~/.bashrc
```

## 2. Issue SSL (get TXT records)
```bash
acme.sh --issue -d domain.com -d '*.domain.com' --dns \
  --yes-I-know-dns-manual-mode-enough-go-ahead-please
```

## 3. Verify your domain
Follow the instructions printed in the console and add the requested `_acme-challenge` TXT record(s) to your DNS zone. Wait a couple of minutes for DNS propagation.

## 4. Complete verification and issue the certificate
Run the same command with `--renew`:
```bash
acme.sh --renew -d domain.com \
  --yes-I-know-dns-manual-mode-enough-go-ahead-please
```

## 5. Install SSL certificate
```bash
acme.sh --install-cert -d domain.com \
  --key-file       /etc/ssl/private/domain.com.key \
  --fullchain-file /etc/ssl/certs/domain.com.crt \
  --reloadcmd      "systemctl reload nginx"
```
*(Adjust or omit `--reloadcmd` if you are not using Nginx.)*

## 6. Use it in Nginx
```nginx
ssl_certificate     /etc/ssl/certs/domain.com.crt;
ssl_certificate_key /etc/ssl/private/domain.com.key;
```
