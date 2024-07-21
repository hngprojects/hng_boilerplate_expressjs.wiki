# # Nginx Setup

1. Ensure if Nginx is installed and Check what version of Nginx is installed if any. Did that using this command:

        `nginx -v`

2. Nginx was installed, but updated because version was 1.18. Updated to 1.26 while keeping the configuration files did that using, first made a copy of configuration:

        `sudo cp -r /etc/nginx /etc/nginx.backup`

3. Next, installed the prerequisites for it to run smoothly using this commands:

        `sudo apt install curl gnupg2 ca-certificates lsb-release ubuntu-keyring`

4. Here, we imported an official nginx signing key so apt can verify the packages authenticity using this command:

        `curl https://nginx.org/keys/nginx_signing.key | gpg --dearmor \
    | sudo tee /usr/share/keyrings/nginx-archive-keyring.gpg >/dev/null`

5. Verified that the downloaded file contains the appropriate key using this command:

       `gpg --dry-run --quiet --no-keyring --import --import-options import-show /usr/share/keyrings/nginx-archive-keyring.gpg`

6. Verified that the output contains the full fingerprint and other keys that are used to sign packages.

7. Next, we set up the apt repository using the mainline packages with the command below:

       `echo "deb [signed-by=/usr/share/keyrings/nginx-archive-keyring.gpg] \http://nginx.org/packages/mainline/ubuntu `lsb_release -cs` nginx" \| sudo tee /etc/apt/sources.list.d/nginx.list`

8. Then, we set up repository pinning to prefer our packages over distributed ones using :

       `echo -e "Package: *\nPin: origin nginx.org\nPin: release o=nginx\nPin-Priority: 900\n" \
    | sudo tee /etc/apt/preferences.d/99nginx`

9. We updated the server using:

        `sudo apt update`

10. Finally, we installed the nginx with:

        `sudo apt install nginx`

# Nginx Configuration 
1. cd into the `etc/nginx/sites-available` directory 

2. Configured the server to listen on port 8000 

# Mapping the DNS
1. Installed snap using:
        `sudo snap install`

2. Installed certbot with this:
        `sudo snap install certbot --classic`

3. Ensured SSL Certificate to the three(3) DNS provided using this:

         `sudo certbot -d deployment.api-expressjs.boilerplate.hng.tech`

         `sudo certbot -d staging.api-expressjs.boilerplate.hng.tech`

         `sudo cerbot -d api-expressjs.boilerplate.hng.tech`