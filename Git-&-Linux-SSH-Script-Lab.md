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
### Personal Access Token: 
```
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
```