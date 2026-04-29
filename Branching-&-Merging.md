# 📘 Day 2 – Branching & Merging

## 🎯 Objective
Students will learn how to:
- Work on multiple features using branches
- Merge code safely
- Handle conflicts

---

## 📘 Concepts

### 🔹 What is a Branch?
A branch is a **separate line of development**.

### 🔹 Why Branching?
- Work on features independently
- Avoid breaking main code

### 🔹 HEAD
HEAD points to the current branch.

---

## 🧑‍💻 Hands-on Commands

# Check branches
git branch

# Create new branch
git branch dev

# Switch branch
git checkout dev

# Create and switch in one step
git checkout -b feature-login

# Add file in feature branch
echo "Login feature" > login.txt
git add .
git commit -m "Added login feature"

# Switch back to main
git checkout main

# Merge branch
git merge feature-login

# View commit graph
git log --graph --oneline

# Create conflict scenario
git checkout -b conflict-branch
echo "Conflict line" > app.txt
git commit -am "Conflict change"

git checkout main
echo "Different change" > app.txt
git commit -am "Main change"

# Try merge (conflict will occur)
git merge conflict-branch

# Resolve conflict manually → then:
git add .
git commit -m "Resolved conflict"

# Stash example
git stash
git stash list
git stash apply

# Reset examples
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1

---

## 🧪 Lab Exercise
1. Create 2 branches: feature1, feature2
2. Make different changes
3. Merge both into main
4. Create conflict and resolve

---

## ⚠️ Common Mistakes
- Directly working on main branch
- Not resolving conflicts properly
- Using `reset --hard` blindly

---

## 💡 Real-Time Scenario
Two developers working on login and payment features simultaneously.

---

## 🧠 

👉 “What happens if two people edit same file?”
👉 “Why not always work on main branch?”