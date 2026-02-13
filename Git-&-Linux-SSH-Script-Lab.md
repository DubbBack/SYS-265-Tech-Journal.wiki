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