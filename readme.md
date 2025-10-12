A quick reference guide for using **Git** and **Linux** commands.

---

## 🧩 GIT

### ⚙️ Setup

```bash
git config --global user.name "firstname lastname"   # Set up your Git username  
git config --global user.email "valid-email@example.com"   # Set up your Git email

### 🏁 Initialization
bash
Copy code
git init                     # Initialize a local Git repository  
git clone "url"               # Clone a repository from GitHub

### 📦 Staging and Status Checks
bash
Copy code
git status                    # Show files that have been edited and staged  
git add [file]                # Stage a file for commit  
git reset [file]              # Unstage a file (remove from commit queue)  
git diff                      # Show unstaged changes  
git commit -m "description"   # Commit staged files with a message

### 🌿 Branching and Merging
bash
Copy code
git branch                    # List all branches  
git branch [branch-name]      # Create a new branch  
git checkout [branch-name]    # Switch to another branch  
git merge [branch-name]       # Merge another branch into the current one  
git log                       # Show all commits in the branch history

## 🐧 LINUX
📁 Files & Folders
bash
Copy code
mkdir [folder-name]               # Create a new folder  
cd [folder-name]                  # Enter a folder  
rm [file-name]                    # Delete a file  
cp [source] [destination]         # Copy content of source file to destination file  
mv [source] [destination]         # Move or rename a file  
touch [file-name]                 # Create a new empty file  
cat [file-name]                   # Display file content  
vi [file-name]                    # Create or edit a file using Vim

### 📂 Directory Navigation
bash
Copy code
ls                               # List files in the current directory  
cd ~                             # Go to the HOME directory  
cd ..                            # Move up one directory level  
cd [path]                        # Change location to a specific directory

