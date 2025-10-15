# Setup
## Install docker

`sudo apt install docker` \
`sudo apt install docker-compose`\
`sudo apt install git`

## Fetch repository
`git clone git@github.com:Sprayer115/CloudAppDev.git` \
`cd CloudAppDev` 

## Setup Environment variables
`cp example.env .env` \
`sudo nano .env ` 

- Enter a POSTGRES_DB, POSTGRES_PASSWORD, and POSTGRES_USER. These can be anything. 
- CERTBOT_EMAIL: Enter an email for certbot notifications 
- Enter your domain as DOMAIN and CERTBOT_DOMAINS
- Enter your Cloudflare api token as CLOUDFLARE_API_TOKEN

Save the document with `ctrl + s` and then `ctrl + x`

## Start the application stack
`sudo docker-compose up -d`

