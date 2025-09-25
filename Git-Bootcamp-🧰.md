# 🧰 Git Bootcamp  

Welcome to the **Git Bootcamp** — the place where mistakes become lessons, and commits become checkpoints in your dev journey.  
This isn’t just Git 101 — this is how you become the **go-to Git person** on any team.  

---

## 🚦 Before You Start  
Run these once to configure Git globally:  

```bash
git --version
git config --global user.name "Jessy"
git config --global user.email "your@email.com"
git config --global init.defaultBranch main
```

> ⚙️ **What does configuring Git globally mean?**  
When you run `git config --global`, you’re telling Git to remember these settings for *every repository on your computer*.  
This is important because Git needs to know **who you are** (name + email) every time you make a commit — that way, the project history shows who wrote what.  
The `init.defaultBranch main` setting simply makes sure your new repositories start on the modern branch name `main` instead of the old default `master`.  
Think of this step as setting up your **developer passport 🛂**: your identity is now stamped onto every project you work on.
