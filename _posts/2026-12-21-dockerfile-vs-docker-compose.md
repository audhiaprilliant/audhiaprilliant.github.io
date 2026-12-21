---
layout: post
title:  "Dockerfile and Docker Compose, Explained"
subtitle: "What each one does, how they work together, and the commands I use every week"
author: audhi
categories: [ article ]
tags: [ programming, docker ]
---
"It works on my machine." Every developer has said this at least once, and every data person too. Your Python script runs fine on your laptop. Then a colleague tries it and gets an error, because they have a different Python version, a library is missing, or the database is not set up the same way.

Docker was made to end this problem. You put your app and everything it needs into a box, and the box runs the same way on every computer. When people start with Docker, two files appear very quickly: the **Dockerfile** and the **compose file** (`compose.yaml`). They look similar, they both talk about images and containers, and many tutorials use them together. So it is easy to mix them up.

In this post I explain both of them with one small example, which I built and tested while writing. I start with the basic words, then the Dockerfile, then Docker Compose, and at the end I compare the two and share the mistakes that I made when I learned them.

### Four words to know first

Before the files, you need four words. Everything else is built on them.

| Word | What it is |
|---|---|
| **Image** | A read-only package with your app, its libraries, and a small operating system. It does not run. It just sits there, ready. |
| **Container** | A running copy of an image. You can start many containers from the same image. |
| **Registry** | A place to store and share images. Docker Hub is the most famous one. `postgres:16` and `python:3.12-slim` come from there. |
| **Volume** | Storage that lives outside the container, so the data is not lost when the container is removed. |

### An analogy from the kitchen

The kitchen picture helped me a lot, so I will use it in the whole post.

- The **Dockerfile** is a **recipe**. It says, step by step, how to make one dish: take this base, add these ingredients, cook like this.
- The **image** is the dish cooked and **frozen**. You cook it once, and it tastes exactly the same wherever you take it.
- A **container** is a **plate being served**. You can serve many plates from the same frozen batch. When the plate is cleaned, whatever was left on it is gone.
- A **volume** is the **fridge**. If you want to keep something after the plate is cleaned, you put it in the fridge.
- A **registry** is the **supermarket freezer**. Sometimes you do not cook at all. You just take a ready meal, like `postgres:16`.
- The **compose file** is the **order for a whole table**: one rendang, one gulai, rice for four, iced tea first. It does not tell you how to cook each dish. It tells the kitchen *which* dishes to serve, how many, and in what order.

So the short version is: **a Dockerfile describes one dish, and Compose describes the whole meal.**

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/docker-dockerfile-vs-compose.png" alt="Diagram. Top: Dockerfile goes through docker build to an image, then through docker run to one or more containers. Bottom: compose.yaml goes through docker compose up to two containers, web and db, inside a network, with a volume for the database data outside" />
  <figcaption>Figure 1: A Dockerfile builds one image, and one image can start many containers. A compose file starts several services together, puts them in one network, and connects the volumes.</figcaption>
</figure>

### The example: a small visit counter

To keep things concrete, I use one tiny web app in this post. It is written in Python with Flask. When you open the page, it saves a row in a PostgreSQL database and tells you how many times the page has been opened. If there is no database, it just says hello.

```python
# app.py
import os

import psycopg
from flask import Flask

app = Flask(__name__)
DB_URL = os.environ.get("DATABASE_URL")


@app.get("/")
def index():
    if not DB_URL:
        return "Hello from inside a container!\n"
    with psycopg.connect(DB_URL) as conn:
        conn.execute("CREATE TABLE IF NOT EXISTS visits (id serial PRIMARY KEY, ts timestamptz DEFAULT now())")
        conn.execute("INSERT INTO visits DEFAULT VALUES")
        n = conn.execute("SELECT count(*) FROM visits").fetchone()[0]
    return f"Hello! This page has been opened {n} times.\n"
```

```text
# requirements.txt
flask==3.1.*
gunicorn==23.*
psycopg[binary]==3.2.*
```

There are two pieces here: our own app, and a database. Keep that in mind, because it is exactly the point where Compose becomes useful.

### Part 1: the Dockerfile

A Dockerfile is a plain text file, usually called just `Dockerfile` with no extension, in the root of your project. Each line is one instruction. Docker reads it from top to bottom and builds an image.

Here is the Dockerfile for our app:

```dockerfile
# 1. Start from an official image that already has Python
FROM python:3.12-slim

# 2. All the next commands run inside /app
WORKDIR /app

# 3. Install the libraries first (this layer is cached)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 4. Then copy our own code
COPY . .

# 5. Do not run as root
RUN useradd --create-home appuser
USER appuser

# 6. Document the port and say how to start the app
EXPOSE 5000
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
```

These are the instructions you will see most often:

| Instruction | What it does |
|---|---|
| `FROM` | The base image to start from. Every Dockerfile begins with it. |
| `WORKDIR` | Sets the folder for the next instructions (and creates it if needed). |
| `COPY` | Copies files from your computer into the image. |
| `RUN` | Runs a command **while building** the image, for example installing libraries. |
| `ENV` | Sets an environment variable that is also there when the container runs. |
| `ARG` | A variable that only exists **during the build**. |
| `EXPOSE` | Says which port the app uses. It is only documentation. It does not open the port. |
| `USER` | Which user runs the next commands and the app. |
| `CMD` | The default command when a container starts. You can replace it in `docker run`. |
| `ENTRYPOINT` | A fixed command for the container. Arguments from `docker run` are added after it. |

A small detail that confused me for a long time: `RUN` happens at **build time** and its result is saved in the image. `CMD` happens at **run time**, every time a container starts. Installing packages is `RUN`. Starting the server is `CMD`.

**Build and run it**

```bash
docker build -t visit-counter .
docker run -d --name hello -p 8000:5000 visit-counter
curl localhost:8000
```

```text
Hello from inside a container!
```

The `-t visit-counter` gives the image a name. The `.` at the end means "use the Dockerfile in this folder". In `docker run`, `-d` runs it in the background, and `-p 8000:5000` connects port 8000 on my laptop to port 5000 inside the container. The order is always **host:container**.

**Why the order of the lines matters**

Docker saves each step as a **layer**, and it reuses layers that did not change. That is why I copy `requirements.txt` and install the libraries *before* I copy the rest of the code. When I change only `app.py` and build again, Docker skips the slow `pip install`. This is what the build log looked like after I changed one line in `app.py`:

```text
#6 [3/6] COPY requirements.txt .
#6 CACHED
#8 [4/6] RUN pip install --no-cache-dir -r requirements.txt
#8 CACHED
#9 [5/6] COPY . .
```

If I had written `COPY . .` first, every small code change would install all the libraries again.

**A few more habits that help**

- Add a `.dockerignore` file, which works like `.gitignore`. Without it, `COPY . .` also copies your `.git` folder, your virtual environment and maybe your `.env` file with passwords.

  ```text
  .git
  __pycache__/
  *.pyc
  .env
  .venv/
  ```

- Use a small base image like `python:3.12-slim`. Our whole image is about 220 MB. The full `python:3.12` image is several times bigger, because it includes many tools that a web app does not need.
- Pin versions (`python:3.12-slim`, not `python:latest`). "Latest" today is not "latest" next year, and that brings back the "works on my machine" problem.
- Do not run your app as root inside the container. Two lines (`useradd` and `USER`) are enough.
- For compiled languages or front-end builds, look at **multi-stage builds**: you build in one big image and copy only the result into a small final image.

### Part 2: the problem with more than one container

Our app runs, but it only says hello. Now I want the counter, so I need PostgreSQL. With only `docker run`, it looks like this:

```bash
docker network create demo-net
docker volume create demo-db-data

docker run -d --name db --network demo-net \
  -e POSTGRES_USER=app -e POSTGRES_PASSWORD=secret -e POSTGRES_DB=appdb \
  -v demo-db-data:/var/lib/postgresql/data \
  postgres:16

docker run -d --name web --network demo-net -p 8000:5000 \
  -e DATABASE_URL=postgresql://app:secret@db:5432/appdb \
  visit-counter
```

It works. I tested it, and the page said "opened 1 times", then "2 times". But look at what I had to remember: create a network so the two containers can talk, create a volume so the data is safe, start the database **first** and wait until it is ready, pass five environment variables, and then do everything in reverse to clean up. Now imagine a project with an API, a database, Redis, a worker and a dashboard. Nobody wants to type this every morning, and nobody remembers it after a two-week holiday.

This is the job of Docker Compose.

### Part 3: Docker Compose

Compose lets you write all of this in one YAML file and start it with one command. The file is usually called `compose.yaml` (the older name `docker-compose.yml` still works). Here is the same setup as above:

```yaml
services:
  web:
    build: .
    ports:
      - "8000:5000"
    environment:
      DATABASE_URL: postgresql://app:secret@db:5432/appdb
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: appdb
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d appdb"]
      interval: 5s
      timeout: 3s
      retries: 5

volumes:
  db-data:
```

Let me go through it:

- **`services`** is the list of containers. Here there are two: `web` and `db`.
- **`build: .`** tells Compose to build the `web` image from the Dockerfile in this folder. This is where the two files meet: **Compose does not replace the Dockerfile, it uses it.**
- **`image: postgres:16`** means "do not build anything, take this ready image from Docker Hub".
- **`ports`** is the same as `-p` in `docker run`: host port first, container port second.
- **`environment`** is the same as `-e`.
- **`volumes`** connects the named volume `db-data` to the folder where PostgreSQL keeps its data. The `volumes:` block at the bottom declares the volume.
- **`depends_on`** with `condition: service_healthy` says: do not start `web` until `db` passes its **healthcheck**. Without the condition, Compose only waits until the database container has *started*, which is not the same as *ready to accept connections*.
- **No network section?** Compose creates one network for the project by itself, and each service can reach the others **by its service name**. That is why the address in `DATABASE_URL` is `db`, not an IP address.

Now the whole thing starts with one command:

```bash
docker compose up -d --build
```

```text
 Container docker-demo-db-1  Started
 Container docker-demo-db-1  Waiting
 Container docker-demo-db-1  Healthy
 Container docker-demo-web-1  Starting
 Container docker-demo-web-1  Started
```

You can see the healthcheck working: Compose starts the database, waits until it is healthy, and only then starts the web app. The containers are named after the folder (`docker-demo`), the service and a number.

```bash
curl localhost:8000
```

```text
Hello! This page has been opened 1 times.
```

To stop everything, `docker compose down`. It removes the containers and the network, but it **keeps the volume**. When I started it again and opened the page, it said "opened 3 times". The data was still in the fridge. When I ran `docker compose down -v` instead, the volume was deleted too, and the counter went back to 1.

**Keep passwords out of the file**

Writing `secret` in `compose.yaml` is fine for a demo, but not for a real project that goes to Git. Compose automatically reads a file called `.env` in the same folder, and you can use its values in the compose file:

```text
# .env (do not commit this file)
DB_PASSWORD=change-me-please
```

```yaml
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
```

You can run `docker compose config` to see the final file with the values filled in. It is also a good way to check for typos before you start anything.

### Dockerfile vs Docker Compose: the differences

| | Dockerfile | Docker Compose |
|---|---|---|
| **Answers the question** | How do I *build* one image? | How do I *run* several containers together? |
| **Kitchen analogy** | The recipe for one dish | The order for the whole table |
| **File** | `Dockerfile` | `compose.yaml` |
| **Format** | Its own instructions (`FROM`, `RUN`, `COPY`, ...) | YAML |
| **Main command** | `docker build` | `docker compose up` |
| **Produces** | An image | Running containers, a network and volumes |
| **Describes** | Base image, files, libraries, start command | Services, ports, environment, volumes, start order |
| **Can be used alone?** | Yes | Yes, if all services use ready images (`image:`) |

The most important row is the first one. The Dockerfile is about **building**. Compose is about **running**. They are not competitors. In most projects you have one Dockerfile for each service that you write yourself, and one compose file that starts all of them together.

### When do I use which?

**Only a Dockerfile** is enough when:

- you have one service and nothing else, for example a small API, a batch script or a scheduled job;
- you deploy to a platform that runs one container at a time, like Google Cloud Run, or to Kubernetes, which has its own files for running containers;
- your CI pipeline only needs to build an image and push it to a registry.

**Docker Compose** is the better tool when:

- your app needs other services: a database, a cache like Redis, a message queue, a vector database;
- you want a new team member to start the whole project with one command on the first day;
- you run integration tests against a real database, not a fake one;
- you want a small deployment on **one** server, for example an internal dashboard or a side project.

**Neither is enough** when you need to run many copies of your app on many servers, with automatic restarts, load balancing and zero-downtime updates. That is the job of an orchestrator like Kubernetes. Compose is designed for one machine.

In my own work, I use Compose almost every day for local development: the app plus a database plus whatever else the project needs. The same Dockerfile then goes to the server or to the cloud.

### The commands I actually use

**Images and containers (Docker)**

| Command | What it does |
|---|---|
| `docker build -t name .` | Build an image from the Dockerfile in this folder |
| `docker images` | List images on your computer |
| `docker run -d -p 8000:5000 --name c1 name` | Start a container in the background |
| `docker ps` / `docker ps -a` | List running containers / all containers |
| `docker logs -f c1` | Follow the logs of a container |
| `docker exec -it c1 sh` | Open a shell inside a running container |
| `docker stop c1` and `docker rm c1` | Stop and then remove a container |
| `docker rmi name` | Remove an image |
| `docker system df` | See how much disk space Docker uses |
| `docker system prune` | Remove stopped containers, unused networks, dangling images and build cache (read the warning first) |

**Projects (Docker Compose)**

| Command | What it does |
|---|---|
| `docker compose up -d` | Start all services in the background |
| `docker compose up -d --build` | Rebuild the images first, then start |
| `docker compose ps` | Status of the services |
| `docker compose logs -f web` | Follow the logs of one service |
| `docker compose exec db psql -U app -d appdb` | Run a command inside a running service |
| `docker compose restart web` | Restart one service |
| `docker compose config` | Show the final configuration (good for finding mistakes) |
| `docker compose down` | Stop and remove containers and the network, **keep** volumes |
| `docker compose down -v` | The same, and **delete the volumes** (your data!) |

### Mistakes I made, so you do not have to

**1. Using `localhost` to reach another container.** Inside a container, `localhost` means *that container itself*, not your laptop and not the database. When I pointed the app at `localhost:5432`, I got:

```text
connection to server at "127.0.0.1", port 5432 failed: Connection refused
```

The fix is to use the service name: `db:5432`.

**2. Changing `requirements.txt` and wondering why nothing changed.** `docker compose up` reuses the old image if it already exists. After you change the Dockerfile or the requirements, use `docker compose up --build`.

**3. Losing data.** A container without a volume loses its data when it is removed. And `docker compose down -v` deletes the volumes on purpose. I once ran it on a local database with a week of test data. Read the command twice before you press Enter.

**4. Thinking `EXPOSE` opens a port.** It does not. Only `-p` in `docker run` or `ports:` in Compose makes the app reachable from your laptop.

**5. Trusting `depends_on` alone.** Without `condition: service_healthy` and a healthcheck, the web app may start before the database is ready, crash, and leave you confused.

**6. Following old tutorials.** You will find two things in older posts. First, the command `docker-compose` with a hyphen. That is Compose version 1, which is no longer supported. Today it is `docker compose`, with a space. Second, a line like `version: "3.8"` at the top of the file. It is not needed anymore. When I added it to my file, Docker told me so:

```text
the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion
```

### Final thoughts

If you remember one sentence from this post, I hope it is this one: **the Dockerfile is the recipe for one dish, and Compose is the order for the whole table.** You write a Dockerfile to build your own app into an image. You write a compose file when that app needs friends, like a database, and you want to start all of them together, in the right order, with one command.

My advice for beginners is to start with the Dockerfile. Build an image, run it, break it, and fix it. When you catch yourself typing long `docker run` commands with networks and volumes, that is the moment to write your first `compose.yaml`. You will probably never go back.

**References**
- Docker documentation, [Dockerfile reference](https://docs.docker.com/reference/dockerfile/).
- Docker documentation, [Docker Compose overview](https://docs.docker.com/compose/) and the [Compose file reference](https://docs.docker.com/reference/compose-file/).
- Docker documentation, [Building best practices](https://docs.docker.com/build/building/best-practices/).
- Docker Hub, the official [postgres](https://hub.docker.com/_/postgres) and [python](https://hub.docker.com/_/python) images.
