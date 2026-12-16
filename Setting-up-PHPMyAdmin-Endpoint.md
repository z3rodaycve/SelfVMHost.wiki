To setup PHPMyAdmin endpoint, follow the steps below. PHPMyAdmin will run inside of a Docker container and allow you to manage your MySQL/MariaDB databases through a web browser.

1. Download **Docker** and **Docker Compose** on your Linux server
2. Create a docker-compose.yml file and add the following configuration
```
services:
  phpmyadmin:
    image: phpmyadmin:latest
    container_name: phpmyadmin
    restart: unless-stopped
    environment:
      PMA_ARBITRARY: 1
    ports:
      - "8080:80
```
> PHA_ARBITRARY: 1 allows you to connect to different MySQL/MariaDB servers by specifying their hostname during login.

3. Start the PHPMyAdmin docker container by running `docker compose up -d`
4. Once installation is complete, open SelfVMHost admin panel and change the PHPMyAdmin endpoint to **http://YOUR_SERVER_IP:8080/** (or you can use Cloudflare Tunnel to forward it to a domain; like phpmyadmin.domain.com)