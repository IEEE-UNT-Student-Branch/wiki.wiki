# IEEE UNT Website Wiki

#### Repository

- https://github.com/IEEE-UNT-Student-Branch/website

## Step‐by‐Step Instructions

#### Version Control Table

| Software | Package Name | Version |
| ------------- | ------------- | ------------- |
| Ubuntu | `N/A` | `20.04` |
| Node.js | `node` | `v16.20.2` |
| MongoDB | `mongodb-org` | `7.0.14` |


#### Install Dependencies

```sh
sudo apt-get install -y git gnupg curl
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
   sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
   --dearmor
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list
sudo apt update -y       # && sudo apt upgrade -y
source ~/.bashrc
nvm install 16.20.2
nvm use 16.20.2
npm i -g pm2
sudo apt install -y nginx certbot python3-certbot-nginx mongodb-org
sudo reboot
```

#### Setup Server Files 

- Localhost (for development)

    ```sh
    sudo mkdir -p /home/HKN && sudo chown $USER /home/HKN && cd /home/HKN
    mkdir db && sudo chown -R mongodb:mongodb db
    sudo chmod 777 db
    sudo chmod 777 /var/log/mongodb
    touch /var/log/mongodb/mongod.log
    sudo systemctl restart mongod        # When in doubt, `sudo systemctl stop mongod && sudo systemctl start mongod`
    mongod --fork --logpath /var/log/mongodb/mongod.log --dbpath db

    # Setup file repository
    cd /home/HKN
    git clone git@github.com:IEEE-UNT-Student-Branch/website.git
    cd website/nginx-setup
    # sudo certbot --nginx -d localhost

    # Link NGINX config files
    sudo ln -s /home/HKN/website/nginx-setup/localhost /etc/nginx/sites-available
    sudo ln -s /home/HKN/website/nginx-setup/localhost /etc/nginx/sites-enabled
    sudo unlink /etc/nginx/sites-enabled/default
    sudo nginx -s reload
    sudo nginx -t

    # Install Node Modules
    cd ../server
    npm install
    ```

- Web-Connected Live Deployment

    ```sh
    sudo mkdir -p /home/HKN && sudo chown $USER /home/HKN && cd /home/HKN
    mkdir db && sudo chown -R mongodb:mongodb db
    sudo chmod 777 db
    sudo chmod 777 /var/log/mongodb
    touch /var/log/mongodb/mongod.log
    sudo systemctl restart mongod        # When in doubt, `sudo systemctl stop mongod && sudo systemctl start mongod`
    mongod --fork --logpath /var/log/mongodb/mongod.log --dbpath db

    # Configure firewall
    sudo ufw enable
    sudo ufw allow 'Nginx HTTP'
    sudo ufw allow 'Nginx HTTPS'

    # Setup file repository
    cd /home/HKN
    git clone git@github.com:IEEE-UNT-Student-Branch/website.git
    cd website/nginx-setup
    sudo certbot --nginx -d ieeeunt.org

    # Link NGINX config files
    sudo ln -s /home/HKN/website/nginx-setup/ieeeunt.org /etc/nginx/sites-available
    sudo ln -s /home/HKN/website/nginx-setup/ieeeunt.org /etc/nginx/sites-enabled
    sudo unlink /etc/nginx/sites-enabled/default
    sudo nginx -s reload
    sudo nginx -t

    # Install Node Modules
    cd ../server
    npm install
    ```

#### Run Server

```sh
# Start a process in terminal
node main.js

# Start a process w/ dev tag (opens the https://ieeeunt.org/server/devlogin endpoint)
node main.js --dev

# Start a daemon process in the background (deployment)
pm2 start main.js
```

#### Stop Server

```sh
# Stop all daemon processes
pm2 kill
```