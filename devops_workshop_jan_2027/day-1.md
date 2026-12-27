# Day 1 Class : Networking, Nginx and Docker

---

## IP, Port and HTTP

### IP address
An IP address is a unique number that identifies a device on a network, so that data knows where to go. It is like a house address: without it, a letter cannot be delivered. A private IP, such as `192.168.1.5`, works only inside a local network like a home or college. A public IP is reachable over the internet.

### Port
One machine runs many applications at the same time, so the IP address alone is not enough. A port is a number that tells which application should receive the request. If the IP is the building address, the port is the flat number. Common ports are 22 for SSH, 80 for HTTP and 443 for HTTPS. `localhost` means your own machine, so `localhost:3000` is the app on port 3000 of your laptop.

### HTTP and HTTPS
HTTP is the set of rules that a browser and a server use to talk to each other. The browser sends a request, for example to open a page, and the server sends back a response with a status code and the content. 200 means success, 404 means the page was not found and 500 means the server had an error. HTTPS is the same communication with encryption, so others on the network cannot read passwords or other data.

```bash
ipconfig        # Windows; use "ip a" on Linux
pwd
ls
```

## DNS

DNS (Domain Name System) is the system that converts a domain name, such as `google.com`, into the IP address of a server. People remember names easily, but computers connect using numbers. It works like the contact list on a phone: you search for a name and get the number. When you open a website, your browser first checks its saved answers. If there is none, a DNS resolver asks other DNS servers step by step until it finds the address.

```text
Browser → DNS resolver → Root → .com server → Domain's DNS server → IP address
```

| Record | Meaning |
|---|---|
| `A` | Name to IPv4 address |
| `AAAA` | Name to IPv6 address |
| `CNAME` | One name pointing to another name |

**TTL** is how long an answer is saved (cached).

```bash
nslookup google.com
```

## CDN

A CDN (Content Delivery Network) is a network of servers placed in different locations that keep copies of a website's files, such as images, CSS and videos. Without it, every user has to fetch files from one main server, even if that server is in another country. With a CDN, the user gets them from a nearby server. It is like keeping a small warehouse in each city instead of sending every order from one main godown. This makes the site load faster and reduces load on the main server, which is called the origin.

```text
User → Nearby CDN server → (only if not cached) → Origin server
```

**Cache hit:** the file is already on the CDN. **Cache miss:** the CDN fetches it from the origin. Examples: Cloudflare, AWS CloudFront.

##  Nginx 

Nginx (pronounced "engine x") is software that runs on a server, receives requests from users and decides what to do with them. It can send files itself, or pass the request to an application running behind it. Think of it as the reception desk of an office: visitors come to the desk first, and the receptionist sends each one to the right person. Users do not reach the application directly, which helps with security. If there are several copies of the app, Nginx can share the requests between them.

| Use | Meaning |
|---|---|
| Web server | Sends HTML, CSS and images directly |
| Reverse proxy | Passes the request to an application behind it |
| Load balancer | Shares requests between several copies of the app |
| SSL termination | Handles HTTPS before passing the request on |
| Caching | Saves responses to answer faster |

```text
User → DNS → CDN → Nginx → App 1 / App 2
```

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

**Say:** `upstream` lists the app copies, `listen` is the port Nginx waits on, and `proxy_pass` forwards the request.

## What is Docker

### Docker
Docker is an open-source containerization platform. It packs an application, its libraries and its dependencies into a lightweight, isolated unit called a **container**, so the application runs the same way on different machines.

For example, your Node app may work on your laptop but fail on a friend's laptop because of a different Node version or a missing package. With Docker, the app carries these with it, which solves the "it works on my machine" problem.

**Core tools**

* **Docker Engine and CLI:** the engine (`dockerd`) builds and runs containers; the `docker` commands tell it what to do.
* **Dockerfile:** a file with the steps to build an image.
* **Docker Compose:** runs several containers together from one file.
* **Docker Desktop:** an app for Windows, macOS and Linux to manage Docker with a screen.
* **Docker Hub:** an online store to download and share images.

**What if a machine does not have Docker?** A Docker image cannot run by itself. The machine needs Docker or another container tool such as Podman. Docker removes the need to install Node and packages separately, but the container tool must be installed.

### Image
An image is a ready package of your app: the code, Node and the libraries. It does not run on its own. Think of it as a recipe.

### Container
A container is an image that is running. If the image is the recipe, the container is the dish made from it. You can make many containers from one image.

### Docker Hub
Docker Hub is like an app store for images. You can download ready images such as `nginx` or `node`, and upload your own.

```text
Dockerfile → build → Image → run → Container
```

**Show:** Containers and Images screens in Docker Desktop.

## Basic Docker commands

We use the ready `nginx` image, so students learn the commands before writing any code.

| Step | Command | What it does |
|---|---|---|
| 1 | `docker version` | Checks that Docker is working |
| 2 | `docker pull nginx` | Downloads the image |
| 3 | `docker images` | Lists images |
| 4 | `docker create --name web -p 8080:80 nginx` | Creates a container but does not start it |
| 5 | `docker start web` | Starts it. Open `http://localhost:8080` |
| 6 | `docker ps` | Lists running containers |
| 7 | `docker logs web` | Shows requests and errors |
| 8 | `docker exec -it web sh` | Goes inside. Try `ls`, then `exit` |
| 9 | `docker stop web` | Stops it |
| 10 | `docker rm web` | Removes it |

## Basic Node code (without Docker)

```bash
mkdir docker-demo
cd docker-demo
```

**app.js**

```javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  console.log('Request received');
  res.send(process.env.MESSAGE || 'Hello from Docker');
});

app.listen(3000, () => console.log('Server running on port 3000'));
```

**package.json**

```json
{
  "name": "docker-demo",
  "version": "1.0.0",
  "scripts": { "start": "node app.js" },
  "dependencies": { "express": "^5.1.0" }
}
```

```bash
npm install
npm start
```

Open `http://localhost:3000`, then press `Ctrl + C`.

##  Dockerfile

A Dockerfile is a plain text file containing step-by-step instructions to build an image. Instead of installing everything by hand on each machine, we write the steps once. Docker reads them from top to bottom, and each step is saved as a layer. When we build again, unchanged layers are reused, which saves time.

```dockerfile
FROM node:24-alpine
WORKDIR /app
COPY package.json ./
RUN npm install --omit=dev
COPY . .
EXPOSE 3000
USER node
CMD ["npm", "start"]
```

| Line | Say this |
|---|---|
| `FROM` | Start from an image that already has Node |
| `WORKDIR` | Work inside `/app` |
| `COPY package.json` | Copy the package list first, for caching |
| `RUN` | Install packages while building |
| `COPY . .` | Copy the code |
| `EXPOSE` | Note the app's port; it does not publish it |
| `USER` | Do not run as root |
| `CMD` | Start the app when the container starts |

**.dockerignore**

```text
node_modules
.env
.git
```

##  Build image and run container

```bash
docker build -t docker-demo:v1 .
docker images
docker run -d -p 3001:3000 --name app docker-demo:v1
docker logs app
docker rm -f app
```

Open `http://localhost:3001` before removing it. `-t` gives the image a name and tag, and `.` means the current folder.

**Shortcut:** we just used `docker run`. It does pull (if needed), create and start in one command, the same steps we did one by one earlier with Nginx.

```bash
docker run -d -p 8080:80 --name web nginx
docker rm -f web
```

`-d` runs in the background, `-p 8080:80` connects laptop port 8080 to container port 80, and `--name` gives a name.

## Reverse proxy with Docker Compose

**Explain:** until now we started one container at a time. Docker Compose starts several from one file. Here Nginx receives the request and forwards it to two copies of our Node app.

```text
Browser → localhost:8080 → Nginx → app1:3000 or app2:3000
```

Inside the `docker-demo` folder, save the Nginx config shown in the theory part as **default.conf**. Then create **compose.yaml**:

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

| Command | What it does |
|---|---|
| `docker compose up -d --build` | Builds and starts everything |
| `docker compose ps` | Shows the services |
| `docker compose logs -f app1 app2` | Shows which app got the request |
| `docker compose down` | Stops and removes everything |

Refresh `http://localhost:8080` a few times. The message changes between App 1 and App 2.

**Say:** only Nginx has a published port. The apps are reached through it, using their service names.

## Practice (1 hour)

| Time | Student task | Done when |
|---|---|---|
| 10 min | Run Nginx on a port of their choice | Page opens |
| 20 min | Create the Node app and Dockerfile | Files ready |
| 15 min | Build and run two containers | Two different messages |
| 15 min | Check logs, open a shell, stop and remove | `docker ps -a` shows their containers removed |