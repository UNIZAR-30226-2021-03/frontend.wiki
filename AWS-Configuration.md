[Backend's AWS Configuration](https://github.com/UNIZAR-30226-2021-03/backend/wiki/AWS-configuration)

[Backend's NoIP Configuration](https://github.com/UNIZAR-30226-2021-03/backend/wiki/Configurar-deployment-de-app---reverse-proxy-nginx-https)


# 1. Launch Instance AWS

Configuration similar to backend's one

* Ubuntu Server
* Free Tier eligible processor and memory
* Same Security Group as backend's (80, 443, 22)
* SSH key frontend_key.pem (preguntar a Javier por clave)

# 2. Install Docker

[Install Docker in Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

# 3. Install NoIP client

- Previously installed `gcc` and `make`

[Install NoIP client Ubuntu](https://www.noip.com/support/knowledgebase/installing-the-linux-dynamic-update-client-on-ubuntu/)

* Chose `eth0` interface
* Selected `keypax.sytes.net` domain name to be updated
* 30 (default) interval for updates
* Mail/Password: barbarosoft@gmail.com/***

(Prompted on installation, may configure later with `/usr/local/bin/noip2 -C`)

# 4. Configure NoIP 

Cannot follow instructions in 'HOW TO START THE CLIENT' section in '/usr/local/src/noip-2.1.9-1/README.FIRST'.

Followed instructions in backend's wiki to create Systemctl Unit. Service that executes `/usr/local/bin/noip2`.

`sudo systemctl [start | enable] noip2.service`

# 5. Logged in GHCR (GitHub Container Repository)

[Publish Images to GHCR](https://dev.to/nikiforovall/publish-images-to-github-container-registry-ghcr-21bp)

* Created token PAT: RWD_packeges with read, write, delete packages permissions
> [!] Token copied for future uses. Cannot be revealed by GitHub again 
* Executed `echo $GCHR_PAT | sudo docker login ghcr.io/unizar-30226-2021-03/frontend -u javiervela --password-stdin` with `GHCR_PAT=*****`

> ****

# 6. Deployment Docker-compose + GitHub Actions

* nginx/: Nginx-certbot Dockerfile + nginx.conf
* app/: App Dockerfile + .dockerfile
* deployment/: Docker-compose + start.sh
* .github/workflows/: build-run.yml

