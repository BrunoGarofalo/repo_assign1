#####################CHEAT SHEET ASIGNMENT 1 ###########################

########### GIT
#SETUP
git config --global user.name “firstname lastname” #to set up first and last name
git config --global user.email “valid-email” #to set up the email of the user pushing the change

#INITIALIZATION
git init #to initialize Git locally
git clone "url" #download repository locally from Github

#STAGING AND STATUS CHECKS
git status #shows the list of files that have been edited and are ready to be committed
git add #commit a file
git reset #remove a file from the commit queue without editing the file
git diff #shows the different of what has been changed but not staged
git commit -m "decsription of changes" #commit the staged file with the provide message

#BRANCHING AND MERGING
git branch #list out all branches
git branch [branch-name] #create a new branch with provided name
git checkout #get out of the current branch and check it out
git merge [branch] #merge the branch history into the current one
git log #show all commits in the current branch history

##########LINUX
#FILES & FOLDERS
mkdir [folder name] #create new folder
cd [folder name] #open folder
rm [file name] #delete file

urce file] [destination file] #copy content of source file to destination file
mv [source file] destination file] #move file from source
touch [file name] #create a new file
cat [file name] #review file content
vi [file name] #create or edit file
#DIRECTORY NAVIGATION
ls #list files in directory
cd ~ #change directory to HOME
cd .. #move up one directory level
cd [path] #change location to a specific directory

