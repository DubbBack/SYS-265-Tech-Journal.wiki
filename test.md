### docker-compose.yaml
```
services:
  web:
    build: ./web
    environment:
      TZ: America/New_York

      # Dev SMTP (Mailpit)
      SMTP_HOST: mailpit
      SMTP_PORT: "1025"
      SMTP_FROM: "timecapsule@local.test"
    ports:
      - "8080:3000"
    volumes:
      - sqlite_data:/data
    depends_on:
      - mailpit
    restart: unless-stopped

  mailpit:
    image: axllent/mailpit:latest
    ports:
      - "8025:8025"   # Mailpit web UI
      - "1025:1025"   # SMTP
    restart: unless-stopped

volumes:
  sqlite_data:
```
```
mkdir web
```
### Docker file
```
FROM node:20-alpine

WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm install --omit=dev

COPY . .

EXPOSE 3000
CMD ["node", "server.js"]
```
### packages.json
```
{
  "name": "timecapsule",
  "version": "1.0.0",
  "main": "server.js",
  "dependencies": {
    "ejs": "^3.1.10",
    "express": "^4.19.2",
    "nodemailer": "^6.9.15",
    "node-cron": "^3.0.3",
    "better-sqlite3": "^11.3.0"
  }
}
```
### nano server.js
```
const express = require("express");
const nodemailer = require("nodemailer");
const cron = require("node-cron");
const Database = require("better-sqlite3");
const path = require("path");

const app = express();
app.use(express.urlencoded({ extended: true }));
app.set("view engine", "ejs");
app.set("views", path.join(__dirname, "views"));

// Persist DB in /data (volume mounted by compose)
const db = new Database("/data/capsules.db");

// Create table if missing
db.exec(`
  CREATE TABLE IF NOT EXISTS capsules (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    to_email TEXT NOT NULL,
    subject TEXT NOT NULL,
    body TEXT NOT NULL,
    send_at TEXT NOT NULL,        -- ISO string
    status TEXT NOT NULL DEFAULT 'PENDING',
    sent_at TEXT,
    error TEXT
  );
`);

const SMTP_HOST = process.env.SMTP_HOST;
const SMTP_PORT = parseInt(process.env.SMTP_PORT || "1025", 10);
const SMTP_FROM = process.env.SMTP_FROM || "timecapsule@local.test";

const transporter = nodemailer.createTransport({
  host: SMTP_HOST,
  port: SMTP_PORT,
  secure: false
});

app.get("/", (req, res) => {
  const jobs = db.prepare(
    "SELECT id, to_email, subject, send_at, status FROM capsules ORDER BY id DESC LIMIT 50"
  ).all();
  res.render("index", { jobs });
});

app.post("/schedule", (req, res) => {
  const { to_email, subject, body, send_at } = req.body;

  // send_at comes from datetime-local (no timezone). Treat it as local and store as ISO-ish string.
  // For simplicity: store exactly what user entered (YYYY-MM-DDTHH:mm).
  db.prepare(
    "INSERT INTO capsules (to_email, subject, body, send_at, status) VALUES (?, ?, ?, ?, 'PENDING')"
  ).run(to_email, subject, body, send_at);

  res.redirect("/");
});

// Scheduler: every minute, send anything due
cron.schedule("* * * * *", async () => {
  try {
    // Compare lexicographically works for "YYYY-MM-DDTHH:mm" format.
    const now = new Date();
    const pad = (n) => String(n).padStart(2, "0");
    const nowLocalKey =
      `${now.getFullYear()}-${pad(now.getMonth() + 1)}-${pad(now.getDate())}` +
      `T${pad(now.getHours())}:${pad(now.getMinutes())}`;

    const due = db.prepare(
      "SELECT * FROM capsules WHERE status='PENDING' AND send_at <= ? ORDER BY send_at ASC LIMIT 20"
    ).all(nowLocalKey);

    for (const job of due) {
      // mark SENDING to reduce double-send risk
      db.prepare("UPDATE capsules SET status='SENDING' WHERE id=?").run(job.id);

      try {
        await transporter.sendMail({
          from: SMTP_FROM,
          to: job.to_email,
          subject: job.subject,
          text: job.body
        });

        db.prepare(
          "UPDATE capsules SET status='SENT', sent_at=? , error=NULL WHERE id=?"
        ).run(new Date().toISOString(), job.id);

        console.log(`Sent capsule ${job.id} to ${job.to_email}`);
      } catch (e) {
        db.prepare(
          "UPDATE capsules SET status='FAILED', error=? WHERE id=?"
        ).run(String(e).slice(0, 2000), job.id);

        console.log(`FAILED capsule ${job.id}:`, e);
      }
    }
  } catch (e) {
    console.log("Scheduler error:", e);
  }
});

app.listen(3000, () => {
  console.log("Time Capsule web running on :3000");
});
```
### mkdir views
* nano index.ejs
```
<!doctype html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>Time Capsule Drop</title>
  </head>
  <body>
    <h1>Schedule an Email Alert</h1>

    <form method="POST" action="/schedule">
      <label>To Email:</label><br />
      <input name="to_email" type="email" required /><br /><br />

      <label>Subject:</label><br />
      <input name="subject" type="text" required /><br /><br />

      <label>Message:</label><br />
      <textarea name="body" rows="6" cols="50" required></textarea><br /><br />

      <label>Send at (local time):</label><br />
      <input name="send_at" type="datetime-local" required /><br /><br />

      <button type="submit">Schedule</button>
    </form>

    <h2>Pending / Sent</h2>
    <ul>
      <% jobs.forEach(j => { %>
        <li>
          <b><%= j.status %></b> — <%= j.to_email %> —
          <%= j.send_at %> — <%= j.subject %>
        </li>
      <% }) %>
    </ul>
  </body>
</html>
```