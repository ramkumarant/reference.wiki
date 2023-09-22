### Configuration
```
git config --global http.sslVerify false
git config --global rebase.autoStash true
git config --global pull.rebase true
git config --global core.longpaths true
git config --global core.autocrlf input
git config --global init.defaultBranch trunk
git config --global diff.guitool kdiff3
git config --global merge.tool kdiff3
git config --global user.name "Ramkumaran T"
git config --global user.email "ramkumaran.t@test.com"
```

### Create a new repository
```
git init
git add README.md
git commit -m "Initial commit"
git branch -M main
git remote add origin <REPO_URL>
git push -u origin main
```

### Push an existing repository
```
git remote add origin <REPO_URL>
git branch -M main
git push -u origin main
```

### Create `develop` branch from `main`
```
git checkout -b develop main
git push -u origin develop 
```

### Delete remote branch `develop`
```
git push -d origin develop

```
### Delete local branch `develop`
```
git branch -d develop
```

### Clone repository with all branches
```
git clone <REPO_URL>
```

### Checkout and pull with rebase
```
git checkout main
git branch --set-upstream-to origin/main main
git pull --rebase --autostash  
git branch -vv
```

### Fetch from all remote branches
```
git pull --all
```

### Rewriting history
```
git rebase -i
```

### List branches
```
git branch
git branch -a
git branch -r
git branch --list
```

### Clear history of all wiki pages
```
git clone
```
Delete .git folder
```
git init
git add .
git commit -m "Initial commit"
git remote add origin <GIT_URL>
git push -u --force origin master
```

### Remove files completely from git repository history
```
git clone <REPO_URL>
```

Change directory to <REPO_NAME>.
```
git show-ref
git update-ref -d refs/original/refs/heads/master
git filter-branch --force --index-filter "git rm -rf --cached --ignore-unmatch test.md" HEAD
git push --force --all
```

### Git
1. linear history
    * fast-forward
    * recursive (3-way)
	
2. divergent history
    * fast-forward (facilitated by rebase)
    * recursive (3-way)

3. history rewriting
    * interactive rebase
    
    
### Generate SSH Key Pairs for Git
1. Generate SSH Key Pair using windows's command ssh-keygen  
ssh-keygen -t rsa -b 2048 -C "ramkumaran.t@gmail.com"  
or  
Generate using puttygen.exe

2. Launch puttygen.exe and import the private key and generate PuTTY Private Key (.ppk) file 

3. Run PuTTY SSH Authentication Agent pageant.exe

4. Add .ppk files 
pageant.exe E:\apps\security\ramkumarant-github.com.ppk

5. Set environment variable
GIT_SSH=C:\Program Files (x86)\GitExtensions\PuTTY\plink.exe

**Note**: In Git Extension, Authentication Agent can be started and SSH Key Pair can be generated
