# The FontsDex Team website

Static site for https://thefontsdex-team.github.io/

## Publish

```bash
cd /home/seif/Documents/nest-pvzdex/github-pages-site
git init
git add .
git commit -m "Add site"
git branch -M main
git remote add origin https://github.com/The-FontsDex-Team/thefontsdex-team.github.io.git
git push -u origin main
```

Then in GitHub repo settings:

- **Settings → Pages**
- Source: **Deploy from a branch**
- Branch: **main** / **/(root)**

The site will publish at:

https://thefontsdex-team.github.io/
