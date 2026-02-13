# Create the N8N tool and create and trigger an email to notify me when Forza Horizon 6 is released
### Create a directory for the Docker application:
```
sudo mkdir email_alerts
cd email_alerts
```
### Create a Docker Compose file with the scheduler container and mailpit container
call it docker-compose.yaml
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
```
docker compose up -d
docker logs -f timecapsule-scheduler
```
## Open the N8N tools dashboard:
Browes to: http://docker01-colin.colin.local:5678  
and also open up: http://docker01-colin.colin.local:8025  
## Creating a schedualed alert:
In the dashboard create a new workflow
### Schedule Trigger:
Click on the plus that says "Add first step..." and search Schedule Trigger  
Set trigger rules:
* Trigger Interval: Days #leave the rest as default  

Exit out of the window to save the settings  
### Date and time:
Next: click the plus next to schedule trigger and search for "Date & Time" > Format a Date  
Set Date format:  
* Date: {{ $today }}
* Format: YYYY-MM-DD  

Exit out of the window to save the settings  
Again: click the plus next to schedule trigger and search for "if"  
Set boolean values:
* value1: {{ $json.formattedDate }}
* value2: 2026-05-19

Exit out of the window to save the settings  
Again: click the plus, that says true, next to Date & Time and search for "Send Email" > Send an Email  
Configure Email Alert:  
* Credential: + Create new credential  
### Now this is where it can vary, Option A, will be to trigger email alerts in Mailpit, Option B, will be to trigger email alerts to be sent onto the internet.
### Option A:
* user: leave blank
* password: leave blank
* host: mailpit
* port: 1025
* SSL: off
### Option B:
* user: colin.woodrow@mymail.champlain.edu
* password: *put your gmail password or app an password*
* host: smtp.gmail.com
* port: 587
* SSL: off
* TLS: on

Click save and then exit the window:
* Operation: Send
* emailalert@local.test
* To Email: colin.woodrow@mymail.champlain.edu
* Email Format: Text

Subject and Text can be what you'd like:  
Now you can exit that window as well, now your email alerts should be set  
To test the alert change value2 in the if condition to todays date  
Execute workflow





