SET UP
1. Clone the repository into your eclipse-workspace
     > open terminal and cd to your eclipse-workspace directory
     > on github click the green "code" button and copy the text
![image](https://github.com/evanjaram/CSE_360_Team_33/assets/144750287/70f1fe8d-0ecc-4211-b991-543762d1058c)

     > type: git clone "paste in the text"    (the quotes need to be included)
2. In eclipse Import existing project into workspace
     > choose the repository that you just cloned
3. Follow the directions on canvas for setting build configuration and runtime environment

TO MAKE CHANGES
1. git checkout main
   > Always git pull in terminal before making any changes
2. git checkout -b nameofbranch
3. Make your changes in eclipse
4. in terminal, git status to check that your changed files are there
5. git add .   (you may need to edit the gitignore file: open gitignore and delete anything inside that file and save it, do git add . again)
6. git commit -m "your commit message here"
7. git push origin HEAD
8. authenticate with your github account through the browser popup
9. go to github page and create a new pull request
   > should be a button at the top of pull requests page
10. create the pr and tell teams chat to look at it
    if situation is dire, just complete the pr yourself