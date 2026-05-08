# INSTALL GIT
sudo apt update
sudo apt install git

# CHECK GIT VERSION
git --version

# CONFIGURE GIT
git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"

# VERIFY CONFIGURATION
git config --list

# CREATE PROJECT DIRECTORY
mkdir git_practice

# ENTER DIRECTORY
cd git_practice

# INITIALIZE GIT REPOSITORY
git init

# CHECK STATUS
git status

# SEE HIDDEN FILES
ls -a

# CREATE FILE
touch app.py

# EDIT FILE
nano app.py

# CHECK STATUS AGAIN
git status

# ADD FILE TO STAGING AREA
git add app.py

# OR ADD ALL FILES
git add .

# COMMIT FILES
git commit -m "First commit"

# VIEW COMMIT HISTORY
git log

# COMPACT LOG
git log --oneline

# RENAME BRANCH TO MAIN
git branch -M main

# ADD GITHUB REMOTE
git remote add origin https://github.com/yourusername/repository.git

# CHECK REMOTE
git remote -v

# PUSH TO GITHUB
git push -u origin main

# MAKE CHANGES TO FILE
nano app.py

# CHECK STATUS
git status

# ADD CHANGES
git add .

# COMMIT CHANGES
git commit -m "Updated app.py"

# PUSH AGAIN
git push

# CREATE NEW BRANCH
git branch feature1

# SWITCH TO BRANCH
git checkout feature1

# CREATE + SWITCH BRANCH TOGETHER
git checkout -b feature1

# MODERN WAY TO CREATE + SWITCH
git switch -c feature1

# SEE ALL BRANCHES
git branch

# SWITCH BACK TO MAIN
git checkout main

# MERGE FEATURE BRANCH INTO MAIN
git merge feature1

# PUSH MERGED CHANGES
git push

# DELETE BRANCH
git branch -d feature1

# CLONE EXISTING REPOSITORY
git clone https://github.com/username/repository.git

# PULL LATEST CHANGES
git pull
