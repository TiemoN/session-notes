steps to create a new remote repository:
-make a new repository on github(preferably the same name as your local one)
-copy the SSH key
-Choose a folder of the new incoming repository then turn it into a repo with "git init"
-pull the SSH key with the "git remote add origin <ssh-repository-key>" command
-pull the contents from the remote repository with the "git pull -u origin" command

- congrats you now are able to pull updates from the remote repository
