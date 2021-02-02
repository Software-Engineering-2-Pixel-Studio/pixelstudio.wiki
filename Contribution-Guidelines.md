## Contributing to Pixel Studio github repo

### Before you start
clone the repository
```sh
$ git clone https://github.com/Software-Engineering-2-Pixel-Studio/pixelstudio
```
then change directory to it with this command:
```sh
$ cd pixelstudio
```

### Update code
The git pull command is used to fetch and download content from a remote repository and immediately update the local repository to match that content.
It is important to use pull command to sync your code with the current code in Main branch.
```sh
$ git pull
```


### Making Changes
Next, create a new branch.
Note: You should name it something concise but relevant to what you're going to work on. Here I've used the name YOUR-BRANCH-NAME to describe what my branch will contain.
```sh
$ git checkout -b YOUR-BRANCH-NAME
```
Now feel free to make changes.
[Git commit] you have to create your branch btw and then create a pull request then code review => then merge to main branch
```sh
git add .
git commit -m "proper commit message(it must be proper name!!! eg. fixed linking issue)"
git push -u origin YOUR-BRANCH-NAME
```
### Submitting Changes
Now that you've written a great new feature, the next step is to commit those changes, and push them to the GitHub repository. Afterwards, you will make a pull request for us to review and merge.
Stage your files:
```sh
$ git add .
```
Commit your changes.
```sh
$ git commit -m 'PROPER COMMIT MESSAGES (eg. Fix linking issue)'
```
Note: Your commit message should concisely describe what you did.
Push the commit to the GitHub repository.
```sh
$ git push origin YOUR-BRANCH-NAME # Remember to use the same name as your own branch!
```
Here, Git will ask you for your username and password. Enter your GitHub username and password here.
Create a pull request.
With all this done, peer code review will be done by two other collaborators after code review your change will be merged to the main branch.
