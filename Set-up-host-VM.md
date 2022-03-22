The Signbank Django app is dockerised, but is currently hosted by a cloud VM running Docker and an NGINX reverse proxy. This document details how this machine can be setup easily.

1. Install docker:
```sh
sudo apt-get update
sudo apt-get install \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
2. Install NGINX
```sh
sudo apt-get install nginx-core
```
3. Setup NGINX reverse proxy for your domain ()
```sh
sudo cat <<EOF >/etc/nginx/sites-enabled/<YOUR-DOMAIN>.conf
server {
    server_name <YOUR-DOMAIN>;

    client_max_body_size 20M; # Increased for video uploads

    location / {
        proxy_pass http://<YOUR-DOMAIN>:8000/;
    }
}
EOF
```
4. Install certbot to create Let's Encrypt certificates
```sh
sudo snap install core; sudo snap refresh core
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
sudo certbot --nginx
```
