# Creating a time capsule email to notify me when Forza Horizon 6 is released
### Create a file called .env to store your information
```
TZ=America/New_York

TO_EMAIL=colin.woodrow@mymail.champlain.edu

SMTP_HOST=smtp.office365.com
SMTP_PORT=587
SMTP_USER=colin.woodrow@mymail.champlain.edu
SMTP_PASS=hvqh hbps bkpv vttn
SMTP_FROM=your_email@example.com
```
Create a docker compose file with
```
services:
  scheduler:
    image: alpine:3.20
    container_name: timecapsule-scheduler
    environment:
      TZ: ${TZ}

      TO_EMAIL: ${TO_EMAIL}

      SMTP_HOST: ${SMTP_HOST}
      SMTP_PORT: ${SMTP_PORT}
      SMTP_USER: ${SMTP_USER}
      SMTP_PASS: ${SMTP_PASS}
      SMTP_FROM: ${SMTP_FROM}
    command: >
      sh -lc '
        apk add --no-cache msmtp ca-certificates tzdata &&
        update-ca-certificates &&

        # msmtp config (STARTTLS on port 587)
        cat > /etc/msmtprc <<EOF
        defaults
        auth           on
        tls            on
        tls_starttls   on
        tls_trust_file /etc/ssl/certs/ca-certificates.crt
        logfile        /dev/stdout

        account        default
        host           $${SMTP_HOST}
        port           $${SMTP_PORT}
        user           $${SMTP_USER}
        password       $${SMTP_PASS}
        from           $${SMTP_FROM}
        EOF
        chmod 600 /etc/msmtprc &&

        # Runs every year on May 19 at 09:00 local container time (TZ env)
        # Change "0 9" to your preferred minute/hour.
        cat > /etc/crontabs/root <<EOF
        SHELL=/bin/sh
        PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

        0 9 19 5 * printf "To: $${TO_EMAIL}\nSubject: Time Capsule Drop\n\nForza Horizon 6 has been released\n" | msmtp -t
        EOF

        echo "Cron installed. Waiting for schedule..." &&
        crond -f -l 8
      '
    restart: unless-stopped

  # Optional: keep this while testing, then delete this whole service
  mailpit:
    image: axllent/mailpit:latest
    container_name: timecapsule-mailpit
    ports:
      - "8025:8025"
      - "1025:1025"
    restart: unless-stopped
```
```
docker compose up -d
docker logs -f timecapsule-scheduler
```


