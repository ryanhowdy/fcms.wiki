1. Create a new droplet
2. SSH into new droplet as root [?](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-22-04)
3. Create a new user with superuser
    1. `adduser XXX`
    2. `usermod -aG sudo XXX`

4. Configure firewall
    1. `ufw allow OpenSSH`
    2. `ufw enable`

5. SSH into droplet as XXX user
6. OPTIONAL - If droplet has less than 1GB ram, [add swap space](https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-22-04).
    1. `sudo fallocate -l 1G /swapfile`
    2. `sudo chmod 600 /swapfile`
    3. `sudo mkswap /swapfile`
    4. `sudo cp /etc/fstab /etc/fstab.bak`
    5. `echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab`

7. Install the [LAMP](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-22-04) or [LEMP](https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-ubuntu-22-04) stack  [?](https://aws.plainenglish.io/deploy-laravel-web-app-in-digitalocean-droplet-with-managed-mysql-fa543dd6e22f)
    1. `sudo apt update`
    2. `sudo apt install apache2`
    3. `sudo ufw allow in "Apache Full"`
    4. `sudo apt install mysql-server`
    5. `sudo mysql`
    6. `ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password by '<ROOT_DB_PASSWORD>';`
    7. `exit`
    8. `sudo mysql_secure_installation`
    9. `sudo apt install php libapache2-mod-php php-mysql`

8. Configure apache vhosts
    1. `sudo mkdir /var/www/fcms`
    2. `sudo chown -R $USER:$USER /var/www/fcms`
    3. `sudo vi /etc/apache2/sites-available/fcms.conf`
    4. 
```
<VirtualHost *:80>
    ServerName fcms
    ServerAlias <YOUR_DOMAIN> 
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/fcms
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```
    5. `sudo a2ensite fcms`
    6. `sudo a2dissite 000-default`
    7. `sudo systemctl reload apache2`

9. Add rest of things laravel needs
    1. `sudo apt install php-mbstring php-xml php-bcmath php-curl`
    2. Install composer [?](https://www.digitalocean.com/community/tutorials/how-to-install-composer-on-ubuntu-22-04-quickstart)
    3. Install nodejs [?](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-22-04)

6. Setup the laravel project
    1. `cd /var/www/html`
    2. `sudo git clone GIT_REPO_URL`
    3. `composer install`
    4. `cp .env.example .env`
    5. `sudo chown -R $USER:www-data /var/www/html/GIT_REPO_URL` [?](https://stackoverflow.com/questions/23411520/how-to-fix-error-laravel-log-could-not-be-opened)
    5. ~~`sudo chmod -R 775 storage/`~~
    6. ~~`sudo chown -R $USER:www-data bootstrap/cache`~~
    6. ~~`sudo chmod -R 775 bootstrap/cache`~~
    7. `php artisan key:generate`

7. Configure Nginx to work with laravel
    1. Copy the Nginx config from laravel's site to /etc/nginx/sites-available/default
    2. Change server_name to your domain or localhost
    3. change root to `/var/www/html/GIT_REPO_URL/public`
    4. Make sure the php version matches what was installed above
    5. `sudo systemctl reload nginx`

[If `npm run dev` is killed unexpectedly, it's probably out of swap space.](https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-22-04)