<branch>: 
git add .
git commit -m "ENH: ~~~ by 사람"
git push origin branch
git checkout master 

<master>:
git pull
git merge branch
git push origin master