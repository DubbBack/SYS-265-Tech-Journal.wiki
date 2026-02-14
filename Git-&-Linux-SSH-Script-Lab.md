### Installing git on docker01:
```
sudo apt update
sudo apt install -y git
git --version
```
Setup for commits:
```
git config --global user.name "Colin Woodrow"
git config --global user.email "colin.woodrow@mymail.champlain.edu"
git config --global init.defaultBranch main
```
Verify the config:
```
git config --global --list
```
### Git Clone:
```
git clone https://github.com/DubbBack/PrivateTechJournal
```
## Problem I encountered, could not authorize credentials during git clone; solution is to add gh to authorize git hub
```
sudo apt install -y gh
gh auth login
```
Log in steps:
* GitHub.com
* HTTPS
* Login with a web browser
```
gh repo clone DubbBack/PrivateTechJournal
```
***
### Create a directory structure
Example of structure: ~/PrivatTechJournal/SYS265/docker01  
Display all files that can be placed our repo:  
```
ls -R
find ~ -maxdepth 2 -type f
```
You can now see all the files that can be moved to our repo you can uses the commands cp or mv to copy/move the files  
If you need to rename a file because of conflicting file names you can also use the mv command, Example:  
```
mv docker-compose.yaml wordpress-docker-compose.yaml
```
A common problem is having your permissions denied to fix just run sudo at the front of the command  
### Git Add, Commit and Push:
Now it is time to send those files we organised into our directory to GitHub  
*** 
First lets check and the status of git
```
cd ~/PrivateTechJournal
git status
```
```
git add SYS265/docker01/
```
```
git commit -m "Update docker01 files for SYS265"
git push
```
<img width="712" height="984" alt="image" src="https://github.com/user-attachments/assets/e4c4d0c5-d3e2-4579-bf64-0adf67e794e9" />

***
### Recovering Deleted files:
<img width="801" height="380" alt="image" src="https://github.com/user-attachments/assets/8acbc474-b8e8-4e68-802c-c4a02c1d040a" />  

## Installing git on Windows (mgmt)
Search in Chrome to find the installation for git on Windows  
Configure with the default settings.  
Open Git Bash and clone your Repo: 
```
cd Desktop/
```
```
git clone https://github.com/DubbBack/PrivatetechJournal
```
Log in to GitHub if it doesn't do it automatically  
Moddify the repo you just added  
```
cd PrivateTechJournal/SYS265
mkdir mgmt01
cd mgmt01
```
```
echo hostname >> README.md
cat README.md
```
```
git add .
git commit -m "README"
git push
```
### Oops, we wanted the actual hostname. Figure out how to use echo to display the hostname in the readme file: 
```
echo "$(hostname)" > README.md
git add .
git commit -m "oops"
git push
```
<img width="885" height="875" alt="image" src="https://github.com/user-attachments/assets/32ef9113-39e6-4be0-9377-62cc27db61fe" />

### Update docker01 so the mgmt directory is added: 
First we need to see if docker is ready to pull
```
git status
```
```
git pull
```
Output should look something like this:  
<img width="636" height="362" alt="image" src="https://github.com/user-attachments/assets/00d05a09-9869-4354-bb12-99e9a9aeefd6" />


