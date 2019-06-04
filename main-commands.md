git pull upstream master

# delete all uncommite file
git clean -f 

#delete one uncommite file
git checkout -- pickle_data.txt

git fetch -ap upstream

## Go to upstream branch
git checkout -t upstream/dima
git branch

## push from upstream branch to private repo
git push -u origin

## get data from my repo
git pull

## get data from upstream repo
git pull upstream <branch_name>

## start postgres
brew services start postgresql
brew services stop postgresql

##run tests
python -m unittest -v name.py