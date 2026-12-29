# Day 2: Docker (Next Part)

Run the commands in PowerShell, inside the `docker-demo` folder. The image `docker-demo:v1` must be built.

---

## 1. Environment variables

An environment variable is a setting given to an application from outside. We do not change the code or build the image again. The same image can show one message for one container and another message for the next. In real projects, things like the database address are passed this way.

Our code reads it with `process.env.MESSAGE`. If nothing is given, it shows `Hello from Docker`.

```bash
# Start container app1 in the background on port 3001 with its own message
docker run -d -p 3001:3000 --name app1 -e MESSAGE="Hello from App 1" docker-demo:v1
# Start container app2 in the background on port 3002 with its own message
docker run -d -p 3002:3000 --name app2 -e MESSAGE="Hello from App 2" docker-demo:v1
```

Open `http://localhost:3001` and `http://localhost:3002`. One image, two containers, two different messages.

With many variables, write them in a file named `.env`:

```text
MESSAGE=Hello from env file
```

```bash
# Force remove: app1 app2 (stops it first if running)
docker rm -f app1 app2
# Start a container and load its variables from the .env file
docker run -d -p 3001:3000 --name app1 --env-file .env docker-demo:v1
# Force remove: app1 (stops it first if running)
docker rm -f app1
```

Do not put a `.env` file with passwords inside the image or on GitHub.

---

## 2. Image layers and tags

An image is built in **layers**, one on top of another. Steps in the Dockerfile that change files add a layer. If a step and the steps before it have not changed, Docker reuses the saved result, so the next build is faster. This is why `package.json` is copied before the rest of the code: a code change does not run `npm install` again.

A **tag** is a label for a version of an image, such as `v1` or `v2`. It helps us know which version is running and go back to an older one. Without a tag, Docker uses `latest`, which does not always mean the newest.

```bash
# Show the layers of an image and their sizes
docker history docker-demo:v1
# Build an image from this folder and name it docker-demo:v2
docker build -t docker-demo:v2 .
# Give the same image another name: docker-demo:stable
docker tag docker-demo:v2 docker-demo:stable
# List the images on this computer
docker images
```

**Practical:** change the message in `app.js`, build `v2` and look for `CACHED` in the output. Run `v1` and `v2` on two ports and compare.

---

## 3. Volumes

Each container has its own files. When the container is removed, those files are removed too. This is a problem for data we want to keep, such as a database. A volume is storage kept outside the container. Think of it as a pen drive: remove one container, plug the same pen drive into another, and the data is still there.

### Named volume (Docker manages the storage)

```bash
# Create a volume to store data
docker volume create mydata
# Write "hello" into a file in the volume, then remove the container
docker run --rm -v mydata:/data alpine sh -c "echo hello > /data/note.txt"
# Read that file from a new container
docker run --rm -v mydata:/data alpine cat /data/note.txt
# List all volumes
docker volume ls
# Delete the volume and its data
docker volume rm mydata
```

The first container wrote the file and was removed. The second container still read `hello`. `alpine` is a very small Linux image, and `--rm` removes the container when it finishes.

### Bind mount (your own folder)

Here a folder from your laptop is shared with the container. It is useful while developing, because changes show at once.

Create a folder `site` with a file `index.html` containing `<h1>My page</h1>`.

```bash
# Start Nginx and show the pages from your site folder
docker run -d --name site -p 8081:80 -v "${PWD}/site:/usr/share/nginx/html:ro" nginx
```

Open `http://localhost:8081`, change the heading, save and refresh. Then run `docker rm -f site`. `ro` means the container can only read the folder.

---

## 4. Networks

Applications often need to talk to each other, for example an app and its database. A Docker network connects containers. On a network that we create, a container can find another one by its **name**, so we do not need to know IP addresses, which can change.

```bash
# Create a private network for containers
docker network create mynet
# Start the app container on that network
docker run -d --name web --network mynet docker-demo:v1
# Start a temporary container and call "web" by its name
docker run --rm --network mynet alpine wget -qO- http://web:3000
# Force remove: web (stops it first if running)
docker rm -f web
# Delete the network
docker network rm mynet
```

The second container asks `web` on port 3000 and gets the message. We did not use `-p`, because `-p` is only needed to reach a container from the laptop.

---

## 5. More in Docker Compose

Compose can also keep data in a volume, read settings from a file and restart a container that crashes.

```yaml
services:
  app:
    build: .
    ports:
      - "3001:3000"
    env_file:
      - .env
    restart: unless-stopped
  web:
    image: nginx
    ports:
      - "8081:80"
    volumes:
      - ./site:/usr/share/nginx/html:ro
      - logs:/var/log/nginx

volumes:
  logs:
```

| Word | Meaning |
|---|---|
| `env_file` | Reads variables from a file |
| `restart: unless-stopped` | Restarts the container if it crashes |
| `./site:/...` | Shares your folder with the container |
| `logs:/...` | Named volume that keeps the data |

```bash
# Build the images and start all services in the background
docker compose up -d --build
# Open a shell inside the app service (type exit to leave)
docker compose exec app sh
# Stop one service without removing it
docker compose stop web
# Start the stopped service again
docker compose start web
# Stop and remove the services and their network
docker compose down
```

`down` keeps named volumes. `docker compose down -v` deletes them too.

**Practical:** keep a `.env` file and a `site` folder ready, start the project, change the message in `.env` and run `docker compose up -d` again.

---

## 6. Troubleshooting

When a container does not work, follow one order: check its **status**, read its **logs**, then **inspect** it. An exit code of 0 usually means it finished normally; any other number means something went wrong.

```bash
# Run a container that fails on purpose (the file does not exist)
docker run --name broken docker-demo:v1 node missing.js
# List all containers, including stopped ones
docker ps -a
# Read what the container printed, including errors
docker logs broken
# Show full details of the container, such as its exit code
docker inspect broken
# Remove the stopped container broken
docker rm broken
```

**Practical:** students find why `broken` stopped and explain it.

---

## 7. Docker Hub

Docker Hub stores images online, so another machine with Docker can download and run your image. Create an account first.

```bash
# Sign in to your Docker Hub account
docker login
# Give the same image another name: <username>/docker-demo:v1
docker tag docker-demo:v1 <username>/docker-demo:v1
# Upload the image to Docker Hub
docker push <username>/docker-demo:v1
```

---

---

## 8. Multi-stage build

One stage prepares things, and the final stage takes only what is needed. This keeps the final image clean and often smaller. Create **Dockerfile.multi**:

```dockerfile
FROM node:24-alpine AS deps
WORKDIR /app
COPY package.json ./
RUN npm install --omit=dev

FROM node:24-alpine
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
USER node
CMD ["node", "app.js"]
```

```bash
# Build an image using the file Dockerfile.multi
docker build -f Dockerfile.multi -t docker-demo:multi .
# List the images on this computer
docker images
```

## Practice tasks

1. Run one image twice with two different messages.
2. Save a file in a volume and read it from a new container.
3. Connect two containers on a network and call one by name.
4. Run the Compose project in section 5.
5. Push an image to Docker Hub.
