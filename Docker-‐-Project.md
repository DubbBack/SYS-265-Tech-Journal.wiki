# Creating a time capsule email to notify me when Forza Horizon 6 is released
### Create a Docker Compose file with the scheduler container and mailpit container
```
services:
  scheduler:
    image: alpine:3.20
    container_name: timecapsule-scheduler
    depends_on:
      - mailpit
    environment:
      TZ: "America/New_York"

      # Who to email (set this)
      TO_EMAIL: "your_email@example.com"

      # Dev SMTP (Mailpit)
      SMTP_HOST: "mailpit"
      SMTP_PORT: "1025"

      # If you later use real SMTP, set these (can be blank for Mailpit)
      SMTP_USER: ""
      SMTP_PASS: ""
      SMTP_FROM: "timecapsule@local.test"
    command: >
      sh -lc '
        apk add --no-cache msmtp ca-certificates tzdata &&
        # msmtp config
        cat > /etc/msmtprc <<EOF
        defaults
        auth           on
        tls            off
        logfile        /dev/stdout

        account        default
        host           $${SMTP_HOST}
        port           $${SMTP_PORT}
        user           $${SMTP_USER}
        password       $${SMTP_PASS}
        from           $${SMTP_FROM}
        EOF
        chmod 600 /etc/msmtprc &&

        # Busybox cron runs /etc/crontabs/root
        # Runs every year on May 19 at 09:00 (server/container TZ)
        # Change 9 0 to your desired hour/minute
        cat > /etc/crontabs/root <<EOF
        SHELL=/bin/sh
        PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

        0 9 19 5 * printf "To: $${TO_EMAIL}\nSubject: Time Capsule Drop\n\nForza Horizon 6 has been released\n" | msmtp -t
        EOF

        echo "Cron installed. Waiting for May 19..." &&
        crond -f -l 8
      '
    restart: unless-stopped

  mailpit:
    image: axllent/mailpit:latest
    container_name: timecapsule-mailpit
    ports:
      - "8025:8025"   # Web UI
      - "1025:1025"   # SMTP
    restart: unless-stopped
```
```
docker compose up -d
docker logs -f timecapsule-scheduler
```


