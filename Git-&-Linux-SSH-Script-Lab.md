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

## Installing git on web01:
```
sudo dnf -y install git
git config --global user.name "DubbBack"
git config --global user.email "colin.woodrow@mymail.champlain.edu"
```
```
ssh-keygen -t ed25519 -C "colin.woodrow@mymail.champlain.edu"
```
```
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```
```
git clone git@github.com:DubbBack/PrivateTechJournal.git
```
### Create a few directories and a shell script called secure-ssh.sh
```
cd ~/PrivateTechJournal/SYS265/
mkdir -p linux/{public-keys,centos7}
cd linux/
ls
```
```
sudo dnf install -y nano
```
```
nano centos7/secure-ssh.sh
```
```
#secure.ssh
#author DubbBack
#creates a new ssh user using $1 parameter
#add a public key from the local repo or curled from the remote repo
#removes ability to ssh in
echo "all your code goes here"
```
```
chmod +x centos7/secure-ssh.sh
cat centos7/secure-ssh.sh
```
### Create an RSA Keypair on web01, with no passphrase required.
```
cd public-keys/
```
### Secure-ssh.sh script
```
#!/bin/bash
# secure-ssh.sh
# Author: [Your Name]
# Purpose: Create a user with SSH key-based authentication only
# Usage: ./secure-ssh.sh <username>

# Check if script is run as root
if [[ $EUID -ne 0 ]]; then
   echo "This script must be run as root (use sudo)"
   exit 1
fi

# Check if username parameter provided
if [ $# -eq 0 ]; then
    echo "Usage: $0 <username>"
    echo "Example: $0 testuser"
    exit 1
fi

# Assign parameter to variable
USERNAME=$1

# Check if user already exists
if id "$USERNAME" &>/dev/null; then
    echo "User $USERNAME already exists"
    exit 1
fi

# Create user with home directory and bash shell
echo "Creating user: $USERNAME"
useradd -m -s /bin/bash "$USERNAME"

# Create .ssh directory for user
echo "Setting up SSH directory"
mkdir -p /home/$USERNAME/.ssh

# Set ownership of .ssh directory
chown $USERNAME:$USERNAME /home/$USERNAME/.ssh

# Set restrictive permissions on .ssh directory
chmod 700 /home/$USERNAME/.ssh

# Copy public key from repository to authorized_keys
# Adjust path based on your repository location
REPO_PATH="/home/yourname/repos/[repo-name]"
PUBKEY_PATH="$REPO_PATH/SYS265/linux/keys/web01.pub"

if [ -f "$PUBKEY_PATH" ]; then
    echo "Installing SSH public key"
    cp "$PUBKEY_PATH" /home/$USERNAME/.ssh/authorized_keys
    
    # Set ownership of authorized_keys
    chown $USERNAME:$USERNAME /home/$USERNAME/.ssh/authorized_keys
    
    # Set restrictive permissions
    chmod 600 /home/$USERNAME/.ssh/authorized_keys
    
    echo "SSH key authentication configured for $USERNAME"
else
    echo "Error: Public key not found at $PUBKEY_PATH"
    echo "Please ensure web01.pub exists in repository"
    exit 1
fi

# Disable password authentication for this user
# User can only login via SSH key
echo "User $USERNAME created successfully"
echo "SSH key-based authentication enabled"
echo "Test with: ssh $USERNAME@$(hostname)"

# Optional: Disable root SSH login (for CentOS/Rocky)
# Ubuntu already has this disabled by default
# Uncomment the following lines for CentOS/Rocky systems:
#
# echo "Disabling root SSH login"
# sed -i 's/^PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config
# sed -i 's/^#PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config
# systemctl restart sshd
# echo "Root SSH login disabled"

exit 0
```
```
git add .
git commit -m "secure-ssh file configured"
git push
```
on docker go here to test the script but first do a git pull
```
cd ~/PrivateTechJournal
git pull
```
```
cd ~/PrivateTechJournal/SYS265/linux/centos7/
sudo ./secure-ssh.sh colintest
```
Go back to web01 and do a paswordless login
```
ssh colintest@docker01-colin.colin.local
```
