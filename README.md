# Niharika & Abhijith: wedding e-invite

Static site (no build step). `index.html` plus `assets/`.

## Push to GitHub
Create an empty **private** repository, then from this folder:

    git init
    git add .
    git commit -m "Wedding e-invite"
    git branch -M main
    git remote add origin https://github.com/<your-username>/<repo>.git
    git push -u origin main

## Deploy on Vercel
Vercel > Add New > Project > import the repo.
Framework preset: **Other**. Leave build command and output directory empty. Deploy.

## Update later
    git add . && git commit -m "Update invite" && git push

Vercel redeploys automatically.
