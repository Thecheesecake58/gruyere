# The Mending Pile

A small hand-made site. Pages: `index.html` (home/about), `photos.html`, `projects.html`, `journal.html`, `contact.html`. Images go in `images/`.

## Adding entries
On photos, projects and journal, copy one `<section class="entry ...">` block, paste it inside `<main>`, then change the text and `<time datetime="YYYY-MM-DD"></time>`. The page sorts newest first.

## Publishing on GitHub Pages
1. Create a new repository on GitHub (public).
2. In this folder run:
   `git init`, `git add .`, `git commit -m "first commit"`, `git branch -M main`,
   `git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git`, `git push -u origin main`
3. On GitHub: Settings > Pages > Source: "Deploy from a branch" > `main` / root > Save.
4. Your site appears at `https://YOUR-USERNAME.github.io/YOUR-REPO/` after a minute or two.
