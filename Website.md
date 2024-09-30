# IEEE UNT Website Wiki

#### Repository

- https://github.com/IEEE-UNT-Student-Branch/website

## Step‐by‐Step Instructions

#### Version Control Table

| Software | Package Name | Version |
| ------------- | ------------- | ------------- |
| Ubuntu | `N/A` | `20.04` |
| Node.js | `node` | `v16.20.2` |
| MongoDB | `mongodb-org` | `7.0.x` |


#### Install Dependencies

```sh
sudo apt-get install -y gnupg curl
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
   sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
   --dearmor
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list
sudo apt update -y && sudo apt upgrade -y
source ~/.bashrc
nvm install 16.20.2
nvm use 16.20.2
npm i -g pm2
sudo apt install -y nginx certbot python3-certbot-nginx mongodb-org
sudo systemctl start mongod
sudo reboot
```

#### Setup Server

```sh
# https://stackoverflow.com/questions/26305279/dont-want-to-have-to-start-mongod-with-sudo-mongod
sudo mkdir -p /home/HKN && sudo chown $USER /home/HKN && cd /home/HKN
mkdir db && sudo chown -R mongodb:mongodb db
sudo chmod 777 /var/log/mongodb
sudo chmod 777 db
sudo systemctl restart mongod        
# When in doubt, stop and start mongod again
# sudo systemctl stop mongod && sudo systemctl start mongod
mongod --fork --logpath /var/log/mongodb/mongod.log --dbpath db
git clone git@github.com:IEEE-UNT-Student-Branch/website.git

# Configure Firewall
sudo apt install nginx
sudo ufw enable
sudo ufw allow 'Nginx HTTP'
sudo ufw allow 'Nginx HTTPS'


```