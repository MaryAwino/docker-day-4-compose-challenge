
# Day 4 — Docker Compose Learning Reflection

## What I worked on

For Day 4 of the KUZA DEV 7 Days of Docker Challenge, I learned how to use Docker Compose to manage multiple containers through a single configuration file.

I created a project with two services: an Apache web server and a MySQL database. I configured both services in `docker-compose.yml` and used Docker Compose commands to start and manage them together.

I accessed my website through `http://localhost:8080` and verified that the MySQL database, `mary_day4_db`, was successfully created.

## What I learned

Before this exercise, I understood how to run individual Docker containers. This challenge helped me understand how multiple containers can work together as one application.

My main lessons were:

- Docker Compose simplifies the management of multi-container applications.
- A YAML file can define services, images, ports, volumes, and environment variables.
- Compose automatically creates a network that allows services to communicate.
- Container logs help identify startup activity and troubleshoot issues.
- MySQL can be verified by connecting directly to its container and running SQL commands.
- Stopping containers is different from removing them.
- Docker images can remain available even after their containers have been removed.

## Challenges and how I addressed them

### 1. Docker socket permissions in WSL

When I initially ran Docker Compose commands without elevated permissions, I received a permission-denied error when accessing the Docker socket.

I resolved this by using `sudo` before Docker commands.

This helped me understand that Docker CLI access depends on the permissions assigned to the user running the commands.

### 2. Protecting environment variables

I initially stored the MySQL environment file inside the project directory.

After reviewing the volume mount, I realized that mounting the entire project directory into Apache could expose files that should not be publicly accessible.

I moved the environment file outside the project directory, restricted its permissions, and supplied it to Compose using `--env-file`.

### 3. Improving the volume mount

I initially mounted the entire project directory into Apache's document root.

I later changed the configuration to mount only `index.html` and added the read-only option `:ro`.

This made the web server's access more restricted and prevented the other project files from being served through Apache.

### 4. Understanding container cleanup

I tested `stop`, `start`, and `down` to understand their differences.

I observed that `stop` preserves containers, `start` restarts existing containers, and `down` removes the containers and the Compose network.

I also confirmed that the downloaded images remained available after cleanup.

## What I found most useful

The most useful part of this challenge was seeing how Apache and MySQL could be managed together using one Compose file.

Inspecting the network and viewing logs helped me understand what was happening behind the scenes instead of simply relying on the fact that the website loaded.

Verifying the database using `SHOW DATABASES;` also helped connect container management with actual database operations.

## What I would improve next time

In future projects, I would:

- Plan the project directory and volume mounts carefully.
- Keep credentials and other sensitive configuration outside version-controlled project files.
- Use appropriate secrets management for production deployments.
- Add persistent storage for databases when data needs to survive container recreation.
- Learn more about service dependencies, health checks, and environment-specific Compose configurations.

## Final thoughts

Day 4 was an important step in my Docker learning journey.

I moved from running individual containers to managing a multi-service application with Docker Compose. I gained practical experience with service configuration, networking, logs, database verification, and container lifecycle management.

Most importantly, I learned to think beyond getting containers running and consider how they communicate, how their files are exposed, and how they should be managed securely.

I look forward to applying these concepts in more advanced containerized applications and DevOps projects.
