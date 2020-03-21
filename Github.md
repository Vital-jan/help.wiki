>new git project:

git init

add to .gitignore file all files & folder not for share

git add * (git add <file | folder>)

git commit -m <commit_message>

git remote add <origin> <url>

git push origin master

***

>clone existing repository:

git clone <url>

***

> refresh existing project:

git remote add <upstream> <url>

git pull upstream master

git push <origin> <branch>

***

git branch - show all branches and current branch

git checkout <branch> - select branch

git checkout -b <branch> - create new branch & switch to it

git commit -am <commit_message> - create a new local commit on current branch

git log - commits history list

git reset --soft <commit_name> - ??

git reset --hard <commit_number>

git revert <commit1> <commit2> <commit...> ???

git merge ???

git remote add <origin> <https://github.com/...> - new connect to remote repository

<origin> - fork

<upstream> - primary repository

git remote remove <origin> - delete remote

git remote - remotes list

git push <origin> <branch>

<origin> - url path to fork

*************

https://ru.stackoverflow.com/questions/431520/%D0%9A%D0%B0%D0%BA-%D0%B2%D0%B5%D1%80%D0%BD%D1%83%D1%82%D1%8C%D1%81%D1%8F-%D0%BE%D1%82%D0%BA%D0%B0%D1%82%D0%B8%D1%82%D1%8C%D1%81%D1%8F-%D0%BA-%D0%B1%D0%BE%D0%BB%D0%B5%D0%B5-%D1%80%D0%B0%D0%BD%D0%BD%D0%B5%D0%BC%D1%83-%D0%BA%D0%BE%D0%BC%D0%BC%D0%B8%D1%82%D1%83

https://marklodato.github.io/visual-git-guide/index-ru.html

*************

How to work on a task:

create a new branch

>git checkout -b branch_name

or switch to existing branch

>git checkout branch_name

make your changes.....

add your changes to local repo

>git add path_to_file_or_folder (. for current)

commit your changes to local repo, message is required

>git commit -m "commit message"

push your changes to remote repo

>git push origin branch_name

go to github to your branch and open PR (pull request)

after at least one +1 you can merge your PR to upstream

How to update master:

>git checkout master

>git pull upstream master

>git push origin master

>git checkout branch_name

>git rebase master