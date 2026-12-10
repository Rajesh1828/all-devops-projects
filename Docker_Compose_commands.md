Docker Compose commands with explanations

Docker Compose is a tool used to define, run, and manage multiple Docker containers using a single YAML configuration file (compose.yaml or docker-compose.yml).

For example, you can run a frontend, backend, and database together using a single command.

1. Docker Compose basic commands

Command

	

Explanation




docker compose version

	

Check the installed Compose version.




docker compose up

	

Create and start services.




docker compose up -d

	

Start services in the background (detached mode).




docker compose down

	

Stop and remove containers and project networks.




docker compose start

	

Start existing stopped containers.




docker compose stop

	

Stop running containers without removing them.




docker compose restart

	

Restart service containers.




docker compose ps

	

List running service containers.




docker compose ps -a

	

List running and stopped service containers.




docker compose ls

	

List running Compose projects.




docker compose pause

	

Pause running services.




docker compose unpause

	

Resume paused services.

2. Build and image commands

Command

	

Explanation




docker compose build

	

Build service images.




docker compose build --no-cache

	

Build images without using cached layers.




docker compose up --build

	

Build images before starting containers.




docker compose up -d --build

	

Build and start containers in the background.




docker compose pull

	

Download service images from a registry.




docker compose push

	

Push service images to a registry.




docker compose images

	

Display images used by created containers.

3. Logs and monitoring commands

Command

	

Explanation




docker compose logs

	

Display logs from services.




docker compose logs -f

	

Continuously monitor live logs.




docker compose logs nginx

	

Display logs of the nginx service.




docker compose logs --tail=100

	

Display the last 100 log lines per container.




docker compose logs -f --tail=100

	

Display recent logs and follow live logs.




docker compose top

	

Display processes running inside containers.




docker compose stats

	

Monitor CPU, memory and network usage in supported Compose versions.

4. Container execution commands

Access a running container:

docker compose exec nginx bash

If Bash is unavailable:

docker compose exec nginx sh

Execute a command inside a running container:

docker compose exec nginx ls -l

Run a one-time command in a new service container:

docker compose run --rm nginx sh

Command

	

Explanation




exec

	

Execute a command inside an existing running container.




run

	

Create a new container to execute a command.




--rm

	

Automatically remove the one-time container after execution.

5. Cleanup commands

Command

	

Explanation




docker compose down

	

Remove containers and project networks.




docker compose down -v

	

Also remove declared non-external named volumes and attached anonymous volumes.




docker compose down --rmi all

	

Also remove service images.




docker compose down --remove-orphans

	

Also remove containers belonging to services no longer defined.




docker compose rm

	

Remove stopped service containers.




docker compose rm -f

	

Remove stopped containers without confirmation.

Warning: docker compose down -v can permanently delete database data stored in Docker volumes.

6. Configuration and advanced commands

Command

	

Explanation




docker compose config

	

Validate and display resolved YAML configuration.




docker compose config -q

	

Validate configuration silently.




docker compose config --services

	

List configured service names.




docker compose up -d --scale web=3

	

Run three instances of the web service, provided there are no conflicting fixed host ports.




docker compose up -d --force-recreate

	

Recreate containers even if configuration hasn't changed.




docker compose up -d --no-deps web

	

Start the web service without starting its dependencies.




docker compose -f custom.yml up -d

	

Use a custom Compose file.




docker compose -p myproject up -d

	

Specify a custom project name.
