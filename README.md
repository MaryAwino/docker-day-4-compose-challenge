
# Day 4: Docker Compose — Managing Multiple Containers

## Overview

This project is part of the **KUZA DEV 7 Days of Docker Challenge**, completed as part of AWS re/Start Cohort 15.

On Day 4, I learned how to use Docker Compose to define, configure, run, inspect, and manage multiple containers through a single YAML configuration file.

I built a simple web application using Apache HTTP Server and connected it to a MySQL database. Both services were managed using Docker Compose.

## Learning objectives

- Understand Docker Compose and why it is useful.
- Create and understand a `docker-compose.yml` file.
- Define multiple services in one Compose project.
- Configure container ports, volumes, and environment variables.
- Understand Docker Compose networking.
- Start, inspect, stop, restart, and remove services.
- View container logs and verify database initialization.
- Apply basic security practices when handling environment variables and mounted files.

## Technologies used

| Technology | Purpose |
|---|---|
| Docker | Containerization platform |
| Docker Compose | Managing multiple containers |
| Apache HTTP Server (`httpd:2.4`) | Serving the website |
| MySQL (`mysql:8`) | Database service |
| Ubuntu on WSL2 | Linux development environment |
| HTML5 | Website content |

## Project structure

```text
Day4/
├── .gitignore
├── docker-compose.yml
├── index.html
├── README.md
└── screenshots/
    ├── 01-project-structure.png
    ├── 02-docker-compose-configuration.png
    ├── 03-compose-config-validation.png
    ├── 04-compose-up-success.png
    ├── 05-running-containers.png
    ├── 06-website-running.png
    ├── 07-docker-compose-images.png
    ├── 08-docker-networks.png
    ├── 09-network-inspection.png
    ├── 10-all-container-logs.png
    ├── 11-apache-logs.png
    ├── 12-mysql-logs.png
    ├── 13-database-verification.png
    ├── 14-compose-start-after-stop.png
    ├── 15-compose-containers-removed.png
    ├── 16-compose-network-removed.png
    ├── 17-docker-images-preserved.png
    └── 18-secure-volume-configuration.png
```

The MySQL environment file, `Day4-secrets.env`, is stored outside the project directory and is not included in this repository.

## Docker Compose configuration

The project uses the following `docker-compose.yml`:

```yaml
services:
  website:
    image: httpd:2.4
    container_name: day4-website
    ports:
      - "8080:80"
    volumes:
      - ./index.html:/usr/local/apache2/htdocs/index.html:ro

  database:
    image: mysql:8
    container_name: day4-database
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: mary_day4_db
```

### Understanding the configuration

**1. Services**

The `services` section defines the containers managed by Docker Compose.

This project has two services:

- `website`: runs Apache HTTP Server.
- `database`: runs MySQL.

**2. Images**

- `httpd:2.4` provides the Apache web server.
- `mysql:8` provides the MySQL database server.

An image is a template used to create a container.

**3. Container names**

The `container_name` property gives each container a recognizable name:

- `day4-website`
- `day4-database`

**4. Port mapping**

```yaml
ports:
  - "8080:80"
```

This maps port 8080 on my computer to port 80 inside the Apache container.

I accessed the website using:

`http://localhost:8080`

**5. Volumes**

```yaml
volumes:
  - ./index.html:/usr/local/apache2/htdocs/index.html:ro
```

This mounts the local HTML file into Apache's document root.

The `:ro` option means read-only. Apache can read the file but cannot modify it.

I initially mounted the entire project directory. I later changed this to mount only `index.html` to avoid exposing documentation, screenshots, and other project files through the web server.

**6. Environment variables**

```yaml
environment:
  MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
  MYSQL_DATABASE: mary_day4_db
```

The MySQL root password is supplied through an environment variable rather than being written directly into the Compose file.

The environment file is stored outside the project directory:

`../Day4-secrets.env`

It is protected with restricted file permissions using:

```bash
chmod 600 ../Day4-secrets.env
```

This allows only its owner to read and write the file.

## Why Docker Compose?

Docker Compose is a tool for defining and managing multi-container Docker applications using a YAML configuration file.

Before using Compose, multiple containers could be started separately using individual `docker run` commands.

Compose simplifies this process by allowing multiple services, their settings, and their relationships to be defined in one place.

### Advantages of Docker Compose

- Manages multiple containers together.
- Reduces repetitive Docker commands.
- Makes application configuration easier to maintain.
- Creates a default network for services.
- Makes starting and stopping an application easier.
- Supports consistent development environments.

### Important Compose concepts

| Concept | Meaning |
|---|---|
| Compose file | YAML file defining the application services |
| Service | A component of the application, such as a website or database |
| Environment variable | A value supplied to configure a container |
| Volume | A mechanism for sharing or persisting files and data |
| Network | Allows containers to communicate |
| Container | A running or stopped instance created from an image |

## Implementation and commands

All Docker commands below were executed from the project directory using `sudo` because the WSL user did not have permission to access the Docker socket directly.

The environment file was supplied with:

```bash
--env-file ../Day4-secrets.env
```

### 1. Validate the Compose configuration

```bash
sudo docker compose --env-file ../Day4-secrets.env config --quiet
```

This checks the Compose configuration and resolves the environment variables without displaying the full configuration.

### 2. Start the application

```bash
sudo docker compose --env-file ../Day4-secrets.env up -d
```

- `up` creates and starts the required services.
- `-d` runs the containers in detached mode, in the background.

Docker Compose pulled the required images, created the default network, and started both containers.

### 3. Check running containers

```bash
sudo docker compose --env-file ../Day4-secrets.env ps
```

This displays the services, their status, and published ports.

### 4. Inspect the images

```bash
sudo docker compose --env-file ../Day4-secrets.env images
```

This displays the images used by the Compose project.

### 5. List Docker networks

```bash
sudo docker network ls
```

Docker Compose automatically created a network named:

`day4_default`

### 6. Inspect the Compose network

```bash
sudo docker network inspect day4_default
```

The inspection showed that both containers were connected to the same bridge network.

They received internal IP addresses:

- Website: `172.18.0.2`
- Database: `172.18.0.3`

This demonstrated that Docker Compose creates a network that allows services in the same project to communicate.

Services can communicate using their Compose service names. For example, the website service could reach the database using the hostname `database` if application code required a database connection.

### 7. View container logs

All service logs:

```bash
sudo docker compose --env-file ../Day4-secrets.env logs
```

Website logs:

```bash
sudo docker compose --env-file ../Day4-secrets.env logs website
```

Database logs:

```bash
sudo docker compose --env-file ../Day4-secrets.env logs database
```

The Apache logs showed successful HTTP requests, including:

`GET / HTTP/1.1" 200 505`

HTTP status code `200` indicates that the website request was successful.

The MySQL logs showed database initialization and that the server became ready for connections.

### 8. Verify the MySQL database

I connected to the MySQL service using:

```bash
sudo docker compose --env-file ../Day4-secrets.env exec database mysql -u root -p
```

The `exec` command runs a command inside an existing running container.

After entering the password interactively, I ran:

```sql
SHOW DATABASES;
```

The output confirmed that `mary_day4_db` had been created successfully.

I exited the MySQL client using:

```sql
exit;
```

### 9. Stop the services

```bash
sudo docker compose --env-file ../Day4-secrets.env stop
```

This stopped both containers without removing them.

### 10. Inspect stopped containers

```bash
sudo docker compose --env-file ../Day4-secrets.env ps -a
```

The containers remained available with an `Exited (0)` status.

### 11. Start the stopped services again

```bash
sudo docker compose --env-file ../Day4-secrets.env start
```

Both existing containers started successfully.

### 12. Remove the Compose application

```bash
sudo docker compose --env-file ../Day4-secrets.env down
```

This stopped and removed the containers and the Compose-created default network.

It did not remove the downloaded images.

### 13. Verify cleanup

Check containers:

```bash
sudo docker compose --env-file ../Day4-secrets.env ps -a
```

Check images:

```bash
sudo docker images
```

Check networks:

```bash
sudo docker network ls
```

The results confirmed that:

- Both Compose containers had been removed.
- The `day4_default` network had been removed.
- The `httpd:2.4` and `mysql:8` images remained available.

## `docker compose stop` versus `docker compose down`

| Command | Stops containers | Removes containers | Removes Compose network | Removes images |
|---|---|---|---|---|
| `docker compose stop` | Yes | No | No | No |
| `docker compose start` | No; starts existing containers | No | No | No |
| `docker compose down` | Yes | Yes | Yes | No, by default |

This practical exercise helped me understand that stopping a container is different from removing it.

## Security considerations and improvements

During the exercise, I identified an important security consideration.

Initially, the project directory was mounted into Apache's document root. Since Apache serves files from that directory, other project files could potentially become accessible through the web server.

I improved the configuration by:

1. Moving the MySQL environment file outside the project directory.
2. Restricting its permissions using `chmod 600`.
3. Mounting only `index.html` instead of the entire project directory.
4. Using the read-only `:ro` mount option.
5. Avoiding hardcoding the MySQL root password in the Compose file.

These improvements reduce accidental exposure of project files and make the configuration safer.

For production environments, secrets should be managed using an appropriate secrets-management solution rather than relying solely on a local environment file.

## Screenshots and practical evidence

The screenshots below document the implementation and verification process.

### Project setup and configuration

![Project structure](screenshots/01-project-structure.png)

![Docker Compose configuration](screenshots/02-docker-compose-configuration.png)

![Compose configuration validation](screenshots/03-compose-config-validation.png)

### Running the application

![Compose startup](screenshots/04-compose-up-success.png)

![Running containers](screenshots/05-running-containers.png)

![Website running](screenshots/06-website-running.png)

### Images and networking

![Docker Compose images](screenshots/07-docker-compose-images.png)

![Docker networks](screenshots/08-docker-networks.png)

![Network inspection](screenshots/09-network-inspection.png)

### Logs and database verification

![All container logs](screenshots/10-all-container-logs.png)

![Apache logs](screenshots/11-apache-logs.png)

![MySQL logs](screenshots/12-mysql-logs.png)

![Database verification](screenshots/13-database-verification.png)

### Container lifecycle and cleanup

![Starting containers after stop](screenshots/14-compose-start-after-stop.png)

![Compose containers removed](screenshots/15-compose-containers-removed.png)

![Compose network removed](screenshots/16-compose-network-removed.png)

![Docker images preserved](screenshots/17-docker-images-preserved.png)

### Security improvement

![Secure volume configuration](screenshots/18-secure-volume-configuration.png)

## Challenges and lessons learned

During this challenge, I learned that:

- Running multiple containers separately can become repetitive, while Docker Compose simplifies the process.
- A Compose project automatically creates a network for its services.
- Containers can communicate over the Compose network using service names.
- `docker compose stop` preserves containers, while `docker compose down` removes them.
- Removing containers does not automatically remove their images.
- Environment variables help separate configuration from application code.
- Mounting an entire directory into a web server can expose files that should not be publicly accessible.
- Read-only mounts help protect files from modification inside a container.
- Container logs are useful for troubleshooting and confirming successful initialization.

## Conclusion

Day 4 strengthened my understanding of multi-container applications and Docker Compose.

I successfully deployed an Apache website and a MySQL database using a single Compose configuration, verified the services, inspected their network, reviewed logs, confirmed database creation, and practiced the container lifecycle.

I also improved the project's security by protecting the environment file and restricting the Apache volume mount.

This challenge provided practical experience with concepts that are important in containerized application development and DevOps workflows.
