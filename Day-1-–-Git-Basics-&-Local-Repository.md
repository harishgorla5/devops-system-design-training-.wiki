# 📘 Day 1 – Git Basics & Local Repository

## 🎯 Objective
By the end of this session, students will:
- Understand what Git is and why it is used
- Work with a local Git repository
- Track file changes and manage versions

---

## 📘 Concepts (Explain Before Commands)

### 🔹 What is Git?
Git is a **distributed version control system** used to track changes in source code.

### 🔹 Why Git in DevOps?
- Tracks changes (who changed what)
- Enables team collaboration
- Supports CI/CD pipelines

### 🔹 Git Architecture
- Working Directory → where you write code
- Staging Area → where you prepare changes
- Repository → where Git stores history
<img width="700" height="513" alt="image" src="https://github.com/user-attachments/assets/5b11698a-274c-4720-85ed-14b3d938d7e2" />

👉 Flow: Working Directory → Staging → Commit → Repository

<img width="780" height="510" alt="image" src="https://github.com/user-attachments/assets/01b6e632-2433-493c-b82c-9e072c91dc30" />

<img width="1400" height="880" alt="image" src="https://github.com/user-attachments/assets/cb6602c8-12f7-48e0-89da-260cccd3a4a6" />



---

## 🧑‍💻 Hands-on Commands (Step-by-Step)

# Check if Git is installed
git --version

# Configure Git (one-time setup)
git config --global user.name "Your Name"
git config --global user.email "your@email.com"

# Verify configuration
git config --list

# Create project folder
mkdir student-app
cd student-app

# Initialize Git repository
git init

# Check repository status
git status

# Create a file
echo "Hello Git" > app.txt

# Add file to staging area
git add app.txt

# Commit file
git commit -m "Added app.txt"

# Modify file
echo "New line added" >> app.txt

# Check difference
git diff

# Add all files
git add .

# Commit again
git commit -m "Updated app.txt"

# View history
git log
git log --oneline

# Remove file
git rm app.txt
git commit -m "Removed file"

# Undo changes
git restore app.txt
git restore --staged app.txt

---

## 🧪 Lab Exercise
1. Create a project called `my-first-repo`
2. Add 2 files (index.html, app.js)
3. Commit changes
4. Modify one file and check `git diff`
5. Commit again

---

## ⚠️ Common Mistakes to Show
- Forgetting `git add`
- Wrong commit messages
- Overwriting files without checking diff

---

## 💡 Real-Time Scenario
A developer writes code locally and commits changes before pushing to remote.

---

## 🧠 Questions 

👉 “What happens if we don’t commit changes?”
👉 “Where exactly is the file stored after commit?”