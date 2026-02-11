# Containerization with Docker
New VM: docker01  
IP Address: 10.0.5.12  
Hostname: docker01-yourname  
<img width="626" height="143" alt="image" src="https://github.com/user-attachments/assets/6255085e-9720-430a-ae7f-5e04052c6575" />  
  
* Heads Up: As discussed earlier, there’s Doc Drift throughout, so please focus & proceed accordingly.   
* Network system, DNS records, hostname, domain suffix, named sudo user, & disable remote root SSH … just via Ubuntu and not CentOS.  
* Note: Ubuntu has a different group for admins than RockyOS. (Hint: use the id command as champuser to figure out what groups your named admin should be in).  

***
### Deliverable 1.  
Screenshot showing PuTTY or powershell SSH session from mgmt01 (use hostname, not ip address).  Elevate to root using sudo -i and within the session, ping champlain.edu.  
<img width="531" height="539" alt="image" src="https://github.com/user-attachments/assets/9a323677-ba1e-4689-9044-92c114a839bf" />  

## Install Docker
Follow the instructions for steps 1-3 on Digitalocean.com Community - How To Install and Use Docker on Ubuntu
### This version of installation is deprecated
### Install prerequisites and create keyrings folder:
```
sudo apt update
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
```
### Add the Docker GPG key:
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```
### Added the Docker repo for Ubuntu 24.04 (noble):
```
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu noble stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
### Update and install Docker:
```
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
### Add user to the docker group:
```
sudo usermod -aG docker colin
```

### Deliverable 2.  
Confirm the Docker Service is running and provide a screenshot similar to the one below:
<img width="621" height="185" alt="image" src="https://github.com/user-attachments/assets/0e5c2903-47bf-4f93-9018-dc08d7cc1f92" />  

### Deliverable 3.  
Confirm that your sudo user can access and print out version information using a screenshot similar to the one below
<img width="519" height="445" alt="image" src="https://github.com/user-attachments/assets/d6013426-0669-4eb0-80f3-4230aab765e2" />  

### Deliverable 4. Docker Hello-World:
After running the docker hello world application as your named user & providing a screenshot similar to the one below, explain what has happened?  
<img width="638" height="456" alt="image" src="https://github.com/user-attachments/assets/f2eed2f5-4bae-42b4-aee3-a7e5e4810cc8" />  

I prompted docker to pull hello-world, it was unable to find it localy so it pulled the image from the docker library with the newest version. After that docker created the container for hello-world from which it prints the confirmation message to show it worked.

### Install Docker-Compose
Complete Step 1 in the following instructions to install Docker Compose.
```
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```
```
sudo chmod +x /usr/local/bin/docker-compose
```
```
docker-compose --version
```
### Deliverable 5.  
Provide a screenshot similar to the one below that shows the docker-compose version.  
<img width="386" height="43" alt="image" src="https://github.com/user-attachments/assets/73616362-3c93-4ed1-98a2-85c268ae198e" />

Hello SYS-265  
The following command pulls down an Arch Linux based docker image, invokes it in a container, and runs  
/bin/echo "HELLO SYS-265 SNOWY DAYS '' before deleting the container.  
### Deliverable 6.  
```
docker run --rm archlinux:latest /bin/echo "HELLO SYS-265"
```
Provide a screenshot similar to the one below showing your "Hello Message":  
<img width="637" height="174" alt="image" src="https://github.com/user-attachments/assets/4e07c5f9-8bf6-4b97-9ee3-b431ba8b74b3" />

You can list the downloaded images on docker01 via the following command.  
```
docker images
```
<img width="761" height="90" alt="image" src="https://github.com/user-attachments/assets/b319a023-9645-4c9c-bad6-1bd3e8cb022e" />  

### Docker Arch Linux Container  
The following commands will:  
Print out the current version of Ubuntu on docker01  
Print out the current version of docker01's linux kernel  
Invoke a container of the stored Ubuntu image as well as an interactive bash command prompt  
Print out the kernel being used by the Ubuntu container   
Deliverable 7.  Provide a screenshot similar to the one below and an answer to the question:  Based upon the version of kernels you see displayed within and outside of the container, what do you think is going on?  
The containers both have the same kernel because the inside of the container gets its kernel from the host which is outside the container.  
<img width="758" height="190" alt="image" src="https://github.com/user-attachments/assets/cd76877c-a10e-48bb-ba6e-8e0f046ad10c" />  

### Docker Web Application:
The following command will pull down the image, application and dependencies associated with a simple python web application.  




Deliverable 8.  Research the docker run command.  What does the -d and -P mean?  
For the Docker run command -d will run the container in detached mode, which means it runs in the background. -P for the docker run command will gather the EXPOSE ports for the image, for all of the expose ports it finds docker maps it to a host.  
### Docker Networking  
Take a look at your output, you should have a data element that looks similar to the one highlighted below, but likely not the same.  
We will call this “PortX” since we are rather creative. <eye_roll>  
Docker has configured packet forwarding on your base OS.  Traffic destined to host PortX/tcp will be sent to the containerized application listening on 80/tcp.  You will need to allow the port (32770/tcp in this case) that shows up in docker ps through your firewalld.  
### Start docker
```
docker run -d -P docker/getting-started
docker ps
```
From the docker ps output, noted the host port mapped to container port 80 (PortX).  
From mgmt01, browsed to:  
```
http://docker01-colin.colin.local:32768
```
Stopped the container:
```
docker stop <container_id>
```
### Deliverable 9.  
Screenshot showing a browsing session between mgmt01 and docker01 on the port shown in docker ps (you may have another port)  
<img width="669" height="446" alt="image" src="https://github.com/user-attachments/assets/b948ab69-292a-432b-8f0a-bbc90f45a519" />

Stop the testapp.  
<img width="589" height="84" alt="image" src="https://github.com/user-attachments/assets/f5a08011-91df-4e69-ba56-38399b9f8e35" />

### Dockerized Wordpress:  
In this example, we will use a docker compose file (docker-compose.yml) to identify the attributes of a wordpress installation to include the operating system, software and database dependencies. We will use docker-compose (as opposed to docker run) to bring up the container.   

Parse instructions on Quickstart: Compose and WordPress to create and configure a new wordpress image.Tip: There are plenty of related sites to achieve this.  

💣Typing a docker-compose.yml file by hand can be an exercise in frustration, if this is the first time you've attempted it.  The yml markup parsing is strictly enforced by docker-compose and is very easy to get wrong. Absolutely never use a tab.  Figure out how you can copy/paste into a file.  
***
Create a working directory:
```
sudo mkdir -p ~/wordpress
cd ~/wordpress
```
Create the compose file:  
```
sudo nano docker-compose.yml
```
Configure docker-compose.yml:  
```
services:
  db:
    image: mysql:8.0
    command: --default-authentication-plugin=mysql_native_password
    restart: always
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wpuser
      MYSQL_PASSWORD: wp_pass
      MYSQL_ROOT_PASSWORD: root_pass
    volumes:
      - db_data:/var/lib/mysql

  wordpress:
    image: wordpress:latest
    restart: always
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wp_pass
      WORDPRESS_DB_NAME: wordpress
    depends_on:
      - db

volumes:
  db_data:
```
Starting WordPress:  
```
docker compose up -d
docker ps
```
From mgmt01, browse to:  
```
http://docker01-colin.colin.local:8080
```
Completed WordPress setup and created a page/post that included:  

SYS-265  
Wu Dong  
(Optional stop when finished):  
```
docker compose down
```
### Deliverable 10.  
Provide a screenshot showing a completed Wordpress installation that contains reference to the course and your name.  You should be accessing it by hostname and not IP address.




### Deliverable 11.  Provide a link to your tech journal.  In addition to your reflection on this lab, Make sure you spend some time on how to:
configure networking and netplan on your Ubuntu system.
The differences in adding a sudo user as well as 
some of the frequently used docker commands you have been exposed to.  
We are raising the bar on tech journal entries.  They should actually be useful and exceptionally well-formatted.

