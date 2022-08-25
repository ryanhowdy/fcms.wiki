1. Create a new droplet
2. SSH into new droplet as root [?](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-22-04)
3. Create a new user with superuser
    1. `adduser XXX`
    2. `usermod -aG sudo XXX`

4. SSH into droplet as XXX user
5. Install the LEMP stack [?](https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-ubuntu-22-04) [?](https://aws.plainenglish.io/deploy-laravel-web-app-in-digitalocean-droplet-with-managed-mysql-fa543dd6e22f)
    1. `sudo apt install nginx`
    2. `sudo apt install php8.1-fpm php-mysql`
    3. Install composer [?](https://www.digitalocean.com/community/tutorials/how-to-install-composer-on-ubuntu-22-04-quickstart)
    
6. Setup the laravel project
    1. `cd /var/www/html`
    2. `sudo git clone GIT_REPO_URL`

