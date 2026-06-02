# Publish this project to GitHub

Your Git identity is already set from last time, so you can go straight to publishing.

## 1. Create an empty repo on GitHub
1. Go to https://github.com/new
2. **Repository name:** `bank-churn-neural-network`
3. **Public**
4. **Leave all "Initialize" checkboxes unchecked** (this repo already has README, LICENSE, .gitignore)
5. Click **Create repository**

## 2. In Terminal, from inside the project folder
```bash
cd ~/Downloads/bank-churn-neural-network

git init
git add .
git commit -m "Bank customer churn prediction with neural networks (notebook, data, charts)"
git branch -M main
git remote add origin https://github.com/thehotpath/bank-churn-neural-network.git
git push -u origin main
```

When prompted: **username** `thehotpath`, **password** = your Personal Access Token
(the same `ghp_...` token you used before; generate a new one at
https://github.com/settings/tokens if needed, with the `repo` scope).

## 3. Confirm
Refresh https://github.com/thehotpath/bank-churn-neural-network — you should see the README
with the three embedded charts, the `data/bank-1.csv` file, the notebook HTML, and the
`assets/charts/` gallery.

## Note on the included data
`data/bank-1.csv` is committed in this repo (as requested). The bank churn dataset is a
widely shared public teaching dataset, but if this was provided through a course, double-check
your program's policy on posting coursework data publicly before sharing the repo.
