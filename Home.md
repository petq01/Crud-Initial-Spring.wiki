qwerasdf

https://www.youtube.com/watch?v=HVsySz-h9r4		tutorial on git terminal
https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/
how to make a git repository
> ------------Terminal git commands---------
> git status

> git help <verb>

> ls -la 			---------		checks all files and other
> 					stuff .git indicates a git repository


> git init		---------		inits a new git repository in current dir

> rm -rf .git			---------	removes an existing git repo in current dir

> git add -A			---------	adds files to staging area

> git commit -m "some comment"	---------	commits files

> git reset <name optional>	---------	removes one or all files from staging area

> git log				---------	shows the commits made with author date and
> 					message

> git clone <url> <some dir>	---------	clones a directory from url to selected dir
> 					takes all the files
> 	
> git remove -v			---------	gives some information on the repository

> git branch -a			---------	shows all local and remove branches in 
> 					green and red colors.

> git diff			---------	shows all changes made

> git pull			---------	pulls the remote depo

> git push <remote> <local>	---------	pushes to the local branch to the remote

> git branch <branch name>	---------	creates a branch in the local repo

> git checkout <branch name>	---------	checks out a local branch(marks it as active)

> git branch --merged		---------	gives info on the merged branches

> git merge <local branch>	---------	merges the active branch to the specified one

> git push <remote> --delete <remote2> ---------	deletes a remote branch

> git branch -d <local branch>	---------	deletes a local branch

> ------------Changing a remote---------

> git remote -v                    ---------          lookup remote 

>  git remote set-url origin [URL:]  	---------	 set new remote url
>  
>  git push -f origin master		---------		push to existing repository



------------------------------
**# rebase function**



` ----`
` git checkout {root master}`
` git fetch`
` git pull origin 2016-07`
` git checkout {our branch}`
`  git rebase 2016-07`
`  git push origin -f freemaker-refactoring`
`  `
` ----`
` when in current branch rebasing`
` git commit locally`
` git fetch`
` git rebase `
` --remove conflicts`
` git add . !!`
` git rebase --continue`
` git add . !!`
` git log`
` git push -f origin {branch} // when in conflict`
