# delete uncommite file
git clean -f 

git fetch -ap upstream

## Go to upstream branch
git checkout -t upstream/dima
git branch

## push from upstream branch to private repo
git push -u origins

## get data from my repo
git pull

## get data from upstream repo
git pull upstream <branch_name>

## start postgres
brew services start postgresql
brew services stop postgresql