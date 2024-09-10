# Jenkins Project Setup Runbook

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
```
