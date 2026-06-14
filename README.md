# Nginx Demo

This guide demonstrates:

1. Reverse Proxy using Nginx
2. Load Balancing using Nginx

---

# Project Structure

```text
.
├── docker-compose.yml
├── app
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
└── nginx
    └── nginx.conf
```

---

# Prerequisites

- Docker Desktop Installed
- Docker Compose Available

---

# Stage 1: Reverse Proxy

In this stage, Nginx acts as a Reverse Proxy and forwards all requests to a single Node.js application.

---

## Step 1: Create Node.js App

### app/package.json

```json
{
  "name": "nginx-demo",
  "version": "1.0.0",
  "main": "server.js",
  "dependencies": {
    "express": "^4.21.0"
  }
}
```

---

### app/server.js

```js
const express = require("express");
const os = require("os");

const app = express();

const PORT = 3000;

const INSTANCE = process.env.INSTANCE_NAME || os.hostname();

app.get("/", (req, res) => {
  res.send(`Hello World from ${INSTANCE}`);
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT} - ${INSTANCE}`);
});
```

---

### app/Dockerfile

```dockerfile
FROM node:18

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["node", "server.js"]
```

---

## Step 2: Configure Nginx

### nginx/nginx.conf

```nginx
events {}

http {
    server {
        listen 80;

        location / {
            proxy_pass http://app1:3000;
        }
    }
}
```

---

## Step 3: Docker Compose

### docker-compose.yml

```yaml
version: "3.9"

services:
  app1:
    build: ./app
    environment:
      - INSTANCE_NAME=App-1

  nginx:
    image: nginx:latest
    ports:
      - "8080:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - app1
```

---

## Run

```bash
docker compose up --build
```

---

## Test

Open:

```text
http://localhost:8080
```

Expected Output:

```text
Hello World from App-1
```

This confirms Reverse Proxy is working correctly.

---

# Stage 2: Load Balancing

Now we will upgrade from one backend server to multiple backend servers and distribute requests using Nginx Load Balancing.

---

## Step 1: Update Docker Compose

Replace docker-compose.yml with:

```yaml
version: "3.9"

services:
  app1:
    build: ./app
    environment:
      - INSTANCE_NAME=App-1

  app2:
    build: ./app
    environment:
      - INSTANCE_NAME=App-2

  app3:
    build: ./app
    environment:
      - INSTANCE_NAME=App-3

  nginx:
    image: nginx:latest
    ports:
      - "8080:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - app1
      - app2
      - app3
```

---

## Step 2: Update Nginx Configuration

Replace nginx/nginx.conf with:

```nginx
events {}

http {

    upstream backend {
        server app1:3000;
        server app2:3000;
        server app3:3000;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://backend;
        }
    }
}
```

---

## How Load Balancing Works

Nginx uses Round Robin by default.

Requests are distributed like:

```text
Request 1 → App-1
Request 2 → App-2
Request 3 → App-3
Request 4 → App-1
Request 5 → App-2
Request 6 → App-3
```

This improves:

- Scalability
- Availability
- Performance
- Fault Tolerance

---

## Run

```bash
docker compose up --build
```

---

## Test

Open:

```text
http://localhost:8080
```

Refresh multiple times.

Expected Responses:

```text
Hello World from App-1
```

```text
Hello World from App-2
```

```text
Hello World from App-3
```

Requests will rotate among all three containers.

This confirms Nginx Load Balancing is working successfully.

---

# Stop Containers

```bash
docker compose down
```

---

# Technologies Used

- Docker
- Docker Compose
- Node.js
- Express.js
- Nginx
- Reverse Proxy
- Load Balancing
