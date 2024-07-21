sudo git clone <url> dev

cd /var/www/aihomework/prod

give permission to the prod directory for the runner to start (sudo chown $USER:$USER .

To install GitHub runner, navigate to the project repository and click on settings/actions then follow the script path to connect with your server

On installation of Nginx, cd /etc/nginx vi nginx.conf and uncomment the sites enabled line

Prevent Direct Push to main or Dev from other teammates or contributors: This is done on the repository settings/branches edit

Right after nodejs installation

node -v
npm -v

install, <sudo npm install -g yarn pnpm>
yarn -v
sudo yarn install
sudo yarn start (dev)
sudo yarn build
sudo yarn prod

Jest for nodejs unit code test/testing

sudo git clone <url> dev

clone the src repo where anybody can access it, cd /var/www/aihomework/dev

check and confirm if the runner is running whenever your GitHub action workflow is not triggering

For the server script, change the startappdev to startappprd.sh and some other content in the server script

granting sudo permission on GitHub action runner without asking sudo password

sudo visudo

dmex ALL=(ALL) NOPASSWD: ALL


nginx site available configuration

server {
    listen 80;
    server _name <dns url>
    location / {
        proxy_pass http://localhost:8080;
       }
}


Encrypting nginx https connection

sudo snap install certbot --classic

sudo certbot -d <dns url>