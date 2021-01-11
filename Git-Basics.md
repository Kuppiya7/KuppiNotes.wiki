### Configuration commands
List configuration
```
git config --[system][global][local] --list
```
Add configuration
```
git config --[system][global][local] --add<config.name> <config.value>
```
Remove configuration
```
git config --[system][global][local] --unset<config.name>
```

example:
```
git config --global --add  user.name "Sathimantha Malalasekera"
git config --global --add  user.email "sathimantha@gmail.com"
git config --global --add core.editor gedit
git config --global --list
```

#### Using credential store
```
git config --global --add credential.helper store
```

### Common commands
Initialize new git
```
git init
```
Status
```
git status
```
Log
```
git log --oneline
```
```
git log --online --name-status
```
Should show if there are untracked files or if worktree is clean.
### Adding and commiting
Add all
```
git add .
```
Commit with message
```
git commit -m "Commit message"
```
commit
```
git commit
```
Add and commit at once. ***This does not commit [untracked]() files**
```
git commit -am "Commit message"
```



### Comparing
Compare current with indexing stage
```
git diff [[--]file name]
```

### Squashing example
```
git log --oneline

git reset --soft 04fcbda
```


### Keep and ignore
#### Keeping needed blank folders
Make a blank file inside blank directories you want to keep. Conventionally this blank file is named `.gitkeep`

#### ignoring files and folders from git
Make a file named `.gitignore` and list all the files and folders to ignore. Ex:
```
Licence
settings/manifest.mf
src/*.log
lib/
```

removing from indexing and working directories
```
git rm
```

removing from indexing stage only. ex:
```
git rm --cached src/Initializer.java
```


### cloud repositories

checking for remote repositories
```
git remote
```