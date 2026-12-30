# Day 3: Nginx, RabbitMQ and CI

Run the commands in PowerShell. Nginx uses the `docker-demo` folder and RabbitMQ uses a new `rabbit-demo` folder. Docker Desktop must be running.

---

## Nginx with Compose

Uses the `docker-demo` folder. Restart the proxy after each change with `docker compose restart proxy`; if the page does not open, check `docker compose logs proxy`.

### Step 0: Add Nginx in front (Day 1 code)

In the `docker-demo` folder you need `app.js`, `package.json`, `Dockerfile`, `.dockerignore`, and these two files.

**default.conf**

```nginx
upstream app {
    server app1:3000;
    server app2:3000;
}

server {
    listen 80;

    location / {
        proxy_pass http://app;
    }
}
```

**compose.yaml** (now add `proxy`, and remove the app ports)

```yaml
services:
  app1:
    build: .
    environment:
      MESSAGE: "Hello from App 1"
  app2:
    build: .
    environment:
      MESSAGE: "Hello from App 2"
  proxy:
    image: nginx
    ports:
      - "8080:80"
    volumes:
      - ./default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - app1
      - app2
```

```bash
# Build the images and start all services in the background
docker compose up -d --build
```

**Test:** refresh `http://localhost:8080`. App 1 and App 2 take turns.

**Why:** `upstream` is the list of apps, `listen` is the port, `location /` matches every path and `proxy_pass` forwards the request.

---

### Step 1: Read the logs (no change)

```bash
# Watch the output of Nginx and both apps live (Ctrl + C to leave)
docker compose logs -f proxy app1 app2
```

**Test:** refresh and show that Nginx receives every request first, then one app gets it. Press `Ctrl + C` to leave.

---

### Step 2: Pass the visitor's details

In `app.js`, add this line inside `app.get`:

```javascript
console.log('Host:', req.headers.host, '| Real IP:', req.headers['x-real-ip']);
```

```bash
# Build the images and start all services in the background
docker compose up -d --build
# Restart Nginx so it reads the new config
docker compose restart proxy
# Watch the output of both apps live
docker compose logs -f app1 app2
```

**Test:** Host shows `app` and Real IP is `undefined`. Now add these lines in `default.conf`, below `proxy_pass`, and restart the proxy:

```nginx
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
```

Refresh and read the logs again. Host and Real IP are now filled.

**Why:** the app only sees Nginx, so Nginx has to tell it who the visitor is.

---

### Step 3: Give one app more requests

Change one line in `upstream`, then restart the proxy.

```nginx
    server app1:3000 weight=3;
```

**Test:** App 1 answers more often than App 2. Remove `weight=3` afterwards.

---

### Step 4: One app goes down

Add this below `proxy_pass`, then restart the proxy.

```nginx
        proxy_connect_timeout 2s;
```

**Test:**

1. `docker compose stop app1` (stops only the first app), then refresh. App 2 still answers.
2. `docker compose stop app2` (stops the second app too), then refresh. An error such as `502 Bad Gateway` appears.
3. `docker compose start app1 app2` (starts both apps again), then `docker compose restart proxy` (restarts Nginx).

**Why:** 502 means Nginx is working, but it cannot get a reply from the app.

---

### Step 5: Let Nginx serve a file

Create the folder `static` with a file `hello.txt`.

In `default.conf`, add this block inside `server`:

```nginx
    location /static/ {
        alias /usr/share/nginx/static/;
        expires 1h;
    }
```

In `compose.yaml`, add this line under the proxy `volumes`:

```yaml
      - ./static:/usr/share/nginx/static:ro
```

```bash
# Apply changes in compose.yaml and start the services
docker compose up -d
# Restart Nginx so it reads the new config
docker compose restart proxy
```

**Test:** open `http://localhost:8080/static/hello.txt`. The app logs show nothing, because Nginx answered itself.

---

### Step 6: Health check

Add inside `server`, then restart the proxy.

```nginx
    location = /health {
        default_type text/plain;
        return 200 "ok\n";
    }
```

**Test:** open `/health`.

---

### Step 7: Rate limiting

Add this at the **top** of `default.conf`, outside every block:

```nginx
limit_req_zone $binary_remote_addr zone=mylimit:10m rate=2r/s;
```

Add this inside `server`, then restart the proxy:

```nginx
    location = /limited {
        limit_req zone=mylimit;
        proxy_pass http://app/;
    }
```

**Test:** open `/limited` and refresh very fast. A `503` error appears.

---

### Final default.conf (your backup)

```nginx
# Limit: 2 requests per second for each user
limit_req_zone $binary_remote_addr zone=mylimit:10m rate=2r/s;

# The app copies
upstream app {
    server app1:3000;
    server app2:3000;
}

server {
    listen 80;
    server_name localhost;

    # Reverse proxy
    location / {
        proxy_pass http://app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 2s;
    }

    # Files served by Nginx itself
    location /static/ {
        alias /usr/share/nginx/static/;
        expires 1h;
    }

    # Simple health check
    location = /health {
        default_type text/plain;
        return 200 "ok\n";
    }

    # Rate limit demo
    location = /limited {
        limit_req zone=mylimit;
        proxy_pass http://app/;
    }
}
```

Finish with `docker compose down`.

## RabbitMQ

RabbitMQ is a message broker. One service puts a message in a queue, and another picks it up when it is ready, so the first one does not have to wait. It is like leaving a parcel at a post office.

```text
API (producer) → Queue → Worker (consumer)
```

**Example:** a shopping app saves the order at once and sends the email later.

## Build the RabbitMQ app

```bash
# Create the project folder
mkdir rabbit-demo
# Go inside that folder
cd rabbit-demo
```

**package.json**

```json
{
  "name": "rabbit-demo",
  "version": "1.0.0",
  "dependencies": {
    "express": "^5.1.0",
    "amqplib": "^0.10.0"
  }
}
```

**api.js** (sends messages)

```javascript
const express = require('express');
const amqp = require('amqplib');

async function start() {
  const conn = await amqp.connect(process.env.RABBIT_URL);
  const channel = await conn.createChannel();
  await channel.assertQueue('orders', { durable: true });

  const app = express();
  app.get('/order', (req, res) => {
    const msg = `Order ${Date.now()}`;
    channel.sendToQueue('orders', Buffer.from(msg), { persistent: true });
    res.send(`Sent: ${msg}`);
  });
  app.listen(3000, () => console.log('API running on port 3000'));
}

start().catch((err) => {
  console.error(err.message);
  process.exit(1);
});
```

**worker.js** (reads messages)

```javascript
const amqp = require('amqplib');

async function start() {
  const conn = await amqp.connect(process.env.RABBIT_URL);
  const channel = await conn.createChannel();
  await channel.assertQueue('orders', { durable: true });

  channel.consume('orders', (msg) => {
    if (!msg) return;
    console.log('Processed:', msg.content.toString());
    channel.ack(msg);
  });
}

start().catch((err) => {
  console.error(err.message);
  process.exit(1);
});
```

**Dockerfile**

```dockerfile
FROM node:24-alpine
WORKDIR /app
COPY package.json ./
RUN npm install --omit=dev
COPY . .
USER node
CMD ["node", "api.js"]
```

**.dockerignore**

```text
node_modules
.env
.git
```

**compose.yaml**

```yaml
services:
  rabbit:
    image: rabbitmq:4-management
    ports:
      - "15672:15672"
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "-q", "check_port_connectivity"]
      interval: 10s
      timeout: 10s
      retries: 10
  api:
    build: .
    environment:
      RABBIT_URL: amqp://guest:guest@rabbit:5672
    ports:
      - "3000:3000"
    depends_on:
      rabbit:
        condition: service_healthy
  worker:
    build: .
    command: ["node", "worker.js"]
    environment:
      RABBIT_URL: amqp://guest:guest@rabbit:5672
    depends_on:
      rabbit:
        condition: service_healthy
```

```bash
# Build the images and start all services in the background
docker compose up -d --build
# Show the status of the services
docker compose ps
# Watch the worker process messages live
docker compose logs -f worker
```

Open `http://localhost:3000/order`. The worker log shows the order. Press `Ctrl + C` to leave the logs.

### Main demo

1. `docker compose stop worker` (stops the service that reads messages)
2. Refresh `/order` five times.
3. Open `http://localhost:15672` (`guest` / `guest`). The `orders` queue shows 5 ready messages.
4. `docker compose start worker` (starts it again). The queue becomes empty.

**Why:** the worker was off, but no order was lost.

## CI with GitHub Actions

CI (Continuous Integration) means that whenever code is pushed, it is built and checked automatically. GitHub Actions does this on GitHub's machines.

Create **.gitignore** with `node_modules` and `.env`, then create **.github/workflows/docker.yml**:

```yaml
name: Build Docker image
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - run: docker build -t rabbit-demo:${{ github.sha }} .
```

Create an empty repository on GitHub, then:

```bash
# Start a Git repository with a branch named main
git init -b main
# Select all files for the next commit
git add .
# Save a snapshot with a message
git commit -m "Add RabbitMQ demo"
# Connect this folder to the GitHub repository
git remote add origin <repository-url>
# Upload the code to GitHub
git push -u origin main
```

Open the **Actions** tab and open each step. Then break the Dockerfile (for example, change `COPY` to `COPPY`), push, and look at the failed build. Fix it and push again.

---

## Practice tasks

| Time | Task | Done when |
|---|---|---|
| 30 min | Add Nginx in front of two apps and stop one app | Page still answers |
| 30 min | Run the RabbitMQ project, stop and start the worker | Queue fills, then empties |
