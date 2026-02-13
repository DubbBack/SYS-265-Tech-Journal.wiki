```
services:
  postgres:
    image: postgres:16-alpine
    container_name: emailalert-postgres
    environment:
      POSTGRES_DB: alert
      POSTGRES_USER: alert
      POSTGRES_PASSWORD: alert_pw
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U alert -d alert"]
      interval: 10s
      timeout: 5s
      retries: 10
    restart: unless-stopped

  n8n:
    image: n8nio/n8n:latest
    container_name: emailalert-n8n
    ports:
      - "5678:5678"
    environment:
      # Fix the secure cookie issue when using HTTP
      N8N_SECURE_COOKIE: "false"

      # Your URL/host settings
      N8N_HOST: "docker01-colin.colin.local"
      N8N_PORT: "5678"
      N8N_PROTOCOL: "http"
      WEBHOOK_URL: "http://docker01-colin.colin.local:5678/"

      # Optional: prevents n8n trying to use task runners (not needed for your project)
      N8N_RUNNERS_ENABLED: "false"

      # Timezone
      GENERIC_TIMEZONE: "America/New_York"

      # Store n8n's internal DB in Postgres
      DB_TYPE: "postgresdb"
      DB_POSTGRESDB_HOST: "postgres"
      DB_POSTGRESDB_PORT: "5432"
      DB_POSTGRESDB_DATABASE: "alert"
      DB_POSTGRESDB_USER: "alert"
      DB_POSTGRESDB_PASSWORD: "alert_pw"
    depends_on:
      postgres:
        condition: service_healthy
    restart: unless-stopped

  mailpit:
    image: axllent/mailpit:latest
    container_name: emailalert-mailpit
    ports:
      - "8025:8025"  # Mailpit web UI
      - "1025:1025"  # SMTP port
    restart: unless-stopped

volumes:
  pgdata:
```