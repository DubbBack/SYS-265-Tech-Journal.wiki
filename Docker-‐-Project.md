```
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: capsule
      POSTGRES_USER: capsule
      POSTGRES_PASSWORD: capsule_pw_change_me
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U capsule -d capsule"]
      interval: 10s
      timeout: 5s
      retries: 10
    networks: [backnet]

  redis:
    image: redis:7-alpine
    networks: [backnet]

  mailpit:
    image: axllent/mailpit:latest
    # SMTP: 1025, Web UI: 8025
    ports:
      - "8025:8025"
      - "1025:1025"
    networks: [backnet]

  api:
    build: ./api
    environment:
      DATABASE_URL: postgresql://capsule:capsule_pw_change_me@db:5432/capsule
      REDIS_URL: redis://redis:6379/0
    ports:
      - "8080:8000"
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    networks: [frontnet, backnet]
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://localhost:8000/health || exit 1"]
      interval: 10s
      timeout: 3s
      retries: 10

  worker:
    build: ./worker
    environment:
      DATABASE_URL: postgresql://capsule:capsule_pw_change_me@db:5432/capsule
      REDIS_URL: redis://redis:6379/0

      # Dev SMTP (Mailpit)
      SMTP_HOST: mailpit
      SMTP_PORT: "1025"
      SMTP_USER: ""
      SMTP_PASS: ""
      SMTP_FROM: "timecapsule@local.test"
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
      mailpit:
        condition: service_started
    networks: [backnet]

volumes:
  pgdata:

networks:
  frontnet:
  backnet:
```