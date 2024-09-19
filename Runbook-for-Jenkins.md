# Jenkins Project Setup Runbook

## Set Up Jenkis Controller
## Step 1: Install Jenkins by following the instructions for the Long Term Support (LTS) release available at [Jenkins](https://www.jenkins.io/doc/book/installing/linux/#debianubuntu) for Debian/Ubuntu.
```
sudo wget -O /usr/share/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
sudo echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]" \
https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt-get update
sudo apt-get install jenkins -y
sudo apt install openjdk-17-jdk -y
java -version
```
## Step 2: To configure Jenkins before starting it, you may need to make changes to Jenkins configuration files or service files.
```
cd /etc/systemd/system/multi-user.target.wants/
sudo vim jenkins.service
```

```
Environment="JENKINS_LISTEN_ADDRESS=127.0.0.1"
Environment="JAVA_OPTS=-Djava.awt.headless=true"
Environment="JENKINS_HOME=/var/lib/jenkins"
Environment="JENKINS_PORT=8081"
LimitNOFILE=8192
```
```
systemctl daemon-reload 
service jenkins restart
systemctl enable jenkins
```
## Step 3: Install Nginx by following the instructions [Running Jenkins with Nginx](https://www.jenkins.io/doc/book/system-administration/reverse-proxy-configuration-with-jenkins/reverse-proxy-configuration-nginx)
```
apt install nginx -y 
cd /etc/nginx/sites-available/
vim jenkins
---------------------------------------------------------------------------------------------------------------------------------------------------------
upstream jenkins {
  keepalive 32; # keepalive connections
  server 127.0.0.1:8080; # jenkins ip and port
}

# Required for Jenkins websocket agents
map $http_upgrade $connection_upgrade {
  default upgrade;
  '' close;
}

server {
  listen          80;       # Listen on port 80 for IPv4 requests

  server_name     jenkins.annasever.top;  # replace 'jenkins.example.com' with your server domain name

  # this is the jenkins web root directory
  # (mentioned in the output of "systemctl cat jenkins")
  root            /var/run/jenkins/war/;

  access_log      /var/log/nginx/jenkins.access.log;
  error_log       /var/log/nginx/jenkins.error.log;

  # pass through headers from Jenkins that Nginx considers invalid
  ignore_invalid_headers off;

  location ~ "^/static/[0-9a-fA-F]{8}\/(.*)$" {
    # rewrite all static files into requests to the root
    # E.g /static/12345678/css/something.css will become /css/something.css
    rewrite "^/static/[0-9a-fA-F]{8}\/(.*)" /$1 last;
  }

  location /userContent {
    # have nginx handle all the static requests to userContent folder
    # note : This is the $JENKINS_HOME dir
    root /var/lib/jenkins/;
    if (!-f $request_filename){
      # this file does not exist, might be a directory or a /**view** url
      rewrite (.*) /$1 last;
      break;
    }
    sendfile on;
  }

  location / {
      sendfile off;
      proxy_pass         http://jenkins;
      proxy_redirect     default;
      proxy_http_version 1.1;

      # Required for Jenkins websocket agents
      proxy_set_header   Connection        $connection_upgrade;
      proxy_set_header   Upgrade           $http_upgrade;

      proxy_set_header   Host              $http_host;
      proxy_set_header   X-Real-IP         $remote_addr;
      proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
      proxy_set_header   X-Forwarded-Proto $scheme;
      proxy_max_temp_file_size 0;

      #this is the maximum upload size
      client_max_body_size       10m;
      client_body_buffer_size    128k;

      proxy_connect_timeout      90;
      proxy_send_timeout         90;
      proxy_read_timeout         90;
      proxy_request_buffering    off; # Required for HTTP CLI commands
  }

}
-----------------------------------------------------------------------------------------------------------------------------------------------------
cd ../sites-enabled/
ln -s ../sites-available/jenkins .
nginx -t
service nginx restart
```
## Step 4: Configure SSL Certificate with Certbot
```
usermod -aG jenkins www-data
snap install --classic certbot
certbot --nginx
vim /etc/nginx/sites-enabled/jenkins
----------------------------------------------
listen 443 ssl http2; #managed by Certbot
----------------------------------------------
nginx -t
systemctl daemon-reload 
service nginx restart
```
## Step 5: Install [Docker](https://docs.docker.com/engine/install/ubuntu/)
```
vim docker.sh
-----------------------------------------------------------------------------------------------------------------------------------------------------
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update

sudo apt-get install -y  docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo apt-get install -y  docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
-----------------------------------------------------------------------------------------------------------------------------------------------------
bash docker.sh 
vim /etc/group
----------------------------------------------
docker:x:988:jenkins
----------------------------------------------
su - jenkins
ssh-keygen
```
## Step 6: Set Up Jenkis Agent
```
sudo apt update && apt upgrade -y
sudo apt install default-jdk
sudo apt install nginx -y
sudo apt install openjdk-17-jdk -y
cd /var
mkdir /opt/jenkins
chown www-data: /opt/jenkins
vim /etc/passwd
----------------------------------------------
www-data:x:33:33:www-data:/var/www:/bin/bash
----------------------------------------------
cd /var/
mkdir www
chown www-data: www/
cd www/
mkdir .ssh
cd .ssh/
vim authorized_keys
----------------------------------------------------
add pub key from jenkins user (jenkins controller)
----------------------------------------------------
cd ../
chown -R www-data: www/
chmod 600 www/.ssh/authorized_keys
```
```
cd
docker login -u annasever
git clone git@github.com:annasever/jenkins_project.git
cd jenkins_project.git/
vim Jenkinsfile
-----------------------------------------------------------------------------------------------------------------------------------------------------
pipeline {
    agent {
        label 'internship_project'
    }

    environment {
        AWS_ACCESS_KEY_ID     = credentials('aws-access-key')
        AWS_SECRET_ACCESS_KEY = credentials('aws-secret-key')
        POSTGRES_DB           = credentials('mydatabase')
        POSTGRES_USER         = credentials('myuser')
        POSTGRES_PASSWORD     = credentials('mypassword')
        MONGO_INITDB_DATABASE = credentials('my_mongo_database')
        GITHUB_WEBHOOK_SECRET = credentials('webhook_secret_credentials')
        DOCKERHUB_CREDENTIALS = credentials('dockerhub_credentials')
        BUILD_VERSION = "${env.BUILD_NUMBER}" 
    }

    triggers {
        githubPush()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scmGit(branches: [[name: '*/develop']], extensions: [], userRemoteConfigs: [[credentialsId: 'jenkins-git-user', url: 'git@github.com:annasever/jenkins_project.git']])
            }
        }

        stage('Build Backend Image') {
            steps {
                catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
                    script {
                        def backendImage = docker.build("${DOCKERHUB_REPO}-backend:${BUILD_VERSION}")
                    }
                }
            }
        }

        stage('Build Frontend Image') {
            steps {
                catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
                    script {
                        dir('frontend') {
                            def frontendImage = docker.build("${DOCKERHUB_REPO}-frontend:${BUILD_VERSION}")
                        }
                    }
                }
            }
        }

        stage('Push to DockerHub') {
            steps {
                script {
                    if (currentBuild.resultIsBetterOrEqualTo('SUCCESS')) {
                        echo "Pushing images to DockerHub with version ${BUILD_VERSION}"

                        docker.image("${DOCKERHUB_REPO}-backend:${BUILD_VERSION}").push("${BUILD_VERSION}")
                        docker.image("${DOCKERHUB_REPO}-backend:latest").push("latest")

                        docker.image("${DOCKERHUB_REPO}-frontend:${BUILD_VERSION}").push("${BUILD_VERSION}")
                        docker.image("${DOCKERHUB_REPO}-frontend:latest").push("latest")
                    } else {
                        echo "Skipping push as one or more builds failed"
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                script {
                    withEnv([
                        "POSTGRES_DB=${POSTGRES_DB}",
                        "POSTGRES_USER=${POSTGRES_USER}",
                        "POSTGRES_PASSWORD=${POSTGRES_PASSWORD}",
                        "MONGO_INITDB_DATABASE=${MONGO_INITDB_DATABASE}"
                    ]) {
                        sh 'docker-compose up -d'
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Build, push, and deployment completed successfully, shutting down containers...'
            script {
                sh 'docker-compose down'
            }
        }

        failure {
            echo 'Build, push, or deployment failed!'
        }
    }
}
-----------------------------------------------------------------------------------------------------------------------------------------------------
```

```
vim docker-compose.yml
-----------------------------------------------------------------------------------------------------------------------------------------------------
version: '3.8'

services:

  backend:
    build:
      context: .
      dockerfile: Dockerfile
    image: annasever/class_schedule/backend:latest 
    container_name: backend    
    ports:
      - "8080:8080"
    depends_on:
      - postgres
      - mongo
      - redis

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile 
    image: annasever/class_schedule/frontend:latest
    container_name: frontend
    ports:
      - "3000:3000"
    depends_on:
      - backend
        
  postgres:
    image: postgres:latest
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:latest
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  mongo:
    image: mongo:latest
    environment:
      MONGO_INITDB_DATABASE: ${MONGO_INITDB_DATABASE}
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db        

volumes:
  postgres_data:
  redis_data:
  mongo_data:
-----------------------------------------------------------------------------------------------------------------------------------------------------
```

