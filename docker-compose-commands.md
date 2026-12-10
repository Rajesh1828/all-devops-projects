# Docker Compose Commands with Explanations

Docker Compose defines and manages multi-container applications using `compose.yaml` or `docker-compose.yml`.

## 1. Basic commands

| Command | Explanation |
|---|---|
| `docker compose version` | Check Compose version. |
| `docker compose up` | Create and start services. |
| `docker compose up -d` | Start services in the background. |
| `docker compose down` | Stop and remove containers and project networks. |
| `docker compose start` | Start existing stopped containers. |
| `docker compose stop` | Stop containers without removing them. |
| `docker compose restart` | Restart containers. |
| `docker compose ps` | List running containers. |
| `docker compose ps -a` | List running and stopped containers. |
| `docker compose ls` | List running Compose projects. |
| `docker compose pause` | Pause services. |
| `docker compose unpause` | Resume services. |

## 2. Build and image commands

| Command | Explanation |
|---|---|
| `docker compose build` | Build service images. |
| `docker compose build --no-cache` | Build without cached layers. |
| `docker compose up --build` | Build images before starting. |
| `docker compose up -d --build` | Build and start in the background. |
| `docker compose pull` | Download service images. |
| `docker compose push` | Push service images to a registry. |
| `docker compose images` | List images used by created containers. |

## 3. Logs and monitoring

| Command | Explanation |
|---|---|
| `docker compose logs` | Display service logs. |
| `docker compose logs -f` | Follow live logs. |
| `docker compose logs nginx` | Show logs for nginx. |
| `docker compose logs --tail=100` | Show last 100 lines per container. |
| `docker compose logs -f --tail=100` | Show recent logs and follow new ones. |
| `docker compose top` | Display running processes. |
| `docker compose stats` | Monitor resource usage (supported versions). |

## 4. Container execution

```bash
docker compose exec nginx bash
docker compose exec nginx sh
docker compose exec nginx ls -l
docker compose run --rm nginx sh
```

- `exec`: Execute a command in an existing running container.
- `run`: Create a new container for a one-time command.
- `--rm`: Remove the one-time container after execution.
- Use `sh` when Bash is unavailable, such as in Alpine images.

## 5. Cleanup commands

| Command | Explanation |
|---|---|
| `docker compose down` | Remove containers and project networks. |
| `docker compose down -v` | Also remove non-external named volumes and attached anonymous volumes. |
| `docker compose down --rmi all` | Also remove service images. |
| `docker compose down --remove-orphans` | Remove containers for services no longer defined. |
| `docker compose rm` | Remove stopped service containers. |
| `docker compose rm -f` | Remove stopped containers without confirmation. |

**Warning:** `docker compose down -v` can permanently delete database data.

## 6. Configuration and advanced commands

| Command | Explanation |
|---|---|
| `docker compose config` | Validate and display resolved configuration. |
| `docker compose config -q` | Validate silently. |
| `docker compose config --services` | List service names. |
| `docker compose up -d --scale web=3` | Run three web replicas (avoid fixed host port conflicts). |
| `docker compose up -d --force-recreate` | Force container recreation. |
| `docker compose up -d --no-deps web` | Start web without its dependencies. |
| `docker compose -f custom.yml up -d` | Use a custom Compose file. |
| `docker compose -p myproject up -d` | Specify a project name. |

## 7. Practical example: Nginx and MySQL

Create a project directory:

```bash
mkdir docker-compose-demo
cd docker-compose-demo
vi docker-compose.yml
```

Add the following YAML:

```yaml
services:
  nginx:
    image: nginx:alpine
    container_name: webserver
    ports:
      - "8080:80"
    restart: unless-stopped

  mysql:
    image: mysql:8.4
    container_name: database
    environment:
      MYSQL_ROOT_PASSWORD: demo123
      MYSQL_DATABASE: mydb
    volumes:
      - mysql_data:/var/lib/mysql
    restart: unless-stopped

volumes:
  mysql_data:
```

Both containers share the default Compose network. Nginx is accessible on host port 8080; MySQL is not published to the host.

### YAML parameters

| Parameter | Explanation |
|---|---|
| `services` | Defines services. |
| `image` | Specifies a Docker image. |
| `container_name` | Assigns a container name. |
| `ports` | Maps host ports to container ports. |
| `environment` | Defines environment variables. |
| `volumes` | Configures persistent storage. |
| `restart` | Defines restart policy. |
| `build` | Specifies build context. |
| `depends_on` | Controls dependency startup order, not readiness by default. |
| `networks` | Configures networking. |
| `healthcheck` | Checks container health. |

### Run and verify

```bash
docker compose config
docker compose up -d
docker compose ps
```

Open [http://localhost:8080](http://localhost:8080) in your browser.

Access MySQL:

```bash
docker compose exec mysql mysql -u root -p
```

Enter `demo123`, then run:

```sql
SHOW DATABASES;
```

The password is for local practice only. Use secure secrets in production.

Monitor logs and clean up:

```bash
docker compose logs -f
# Press Ctrl+C to exit log monitoring.
docker compose down
```

## 8. Container lifecycle

```mermaid
flowchart TD
    A[compose.yaml] --> B[Build or pull images]
    B --> C[docker compose up -d]
    C --> D[Verify with ps and logs]
    D --> E[docker compose stop]
    D --> F[docker compose down]
    E --> G[docker compose start]
```

## 9. Compose V1 vs V2

| Legacy V1 | Modern V2 syntax |
|---|---|
| `docker-compose --version` | `docker compose version` |
| `docker-compose up -d` | `docker compose up -d` |
| `docker-compose down` | `docker compose down` |
| `docker-compose ps` | `docker compose ps` |
| `docker-compose logs` | `docker compose logs` |
| Python standalone tool | Go-based Docker CLI plugin |

On macOS with Docker Desktop, prefer the modern `docker compose` syntax.

## 10. DevOps quick reference

```bash
docker compose version
docker compose config
docker compose build
docker compose pull
docker compose up -d
docker compose ps -a
docker compose logs -f
docker compose exec nginx sh
docker compose restart
docker compose stop
docker compose start
docker compose down
# Destructive: removes volumes as well.
docker compose down -v
```

Official documentation: [Docker Compose CLI reference](https://docs.docker.com/reference/cli/docker/compose/)
