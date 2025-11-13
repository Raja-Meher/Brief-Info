# Brief-Info

A brief description about git and git hub
`<br>`
Author - Raja Meher

git --version    	 			// for check version
ls 						// for lists

cd (change diarectory)		// for change folder

ls -a 					// for hidden files

cd .. 					// for back to mother folder

mkdir 					// for create new folder

git remote add origin `<link>`	// for set new repo

git remote -v 				// for verify remote

git branch 				// for check branch

git branch -M main			// to rename branch

git push origin main 		// to push

git push -u origin main 		// to set push at roigin main for all time

`<br>` 

git checkout `<- branch name ->`			// to navigate new branch

git checkout -b  `<- new branch name ->`		// to create new branch

git branch -d `<- branch name ->`			// to delete branch

git merge `<origin name>`					// to  merge both branch

git pull origin main 						// to pull all code from origin

`<br>`

case-1 => stagged changes

git reset `<file naame>`

git reset

case-2 => commited changes ( for one commit)

git reset HEAD~1

case-3 => commited changes  (many commits)

git reset `<hash code>`

git reset --hard

<hr>

`<h3>Untracked`

new files that git doesn't track yet

`<h3>modified`

changed file

`<h3>staged`

file is ready to be commit

`<h3>unmodified`

unchanged

<hr>

<h2>Steps to upload

1. git init
2. git add `<filename>/ git add .`
3. git commit -m "message"
4. git push origin main 				// for upload in github
