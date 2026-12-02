# Portfolio

Plain HTML + CSS. There's no build step, no framework, and nothing to install. Edit a file, push it, and the site updates.

## Structure

```
index.html                  Home: hero, 3 featured projects, short about, contact
about.html                  Long about: bio, skills, experience, coursework, certifications
projects/index.html         Project home: one card per project
projects/project-template.html   Copy this for each new project page
assets/css/style.css        All styling (colors at the top under :root)
assets/img/                 Images (make a subfolder per project)
assets/resume.pdf           Your resume (replace the placeholder)
docs/                       Optional: project documentation PDFs
404.html                    "Page not found" page
```

## Put it online (free)

1. Create a GitHub account if you don't have one.
2. New repository named **`yourusername.github.io`** (exactly that). The site will live at `https://yourusername.github.io`.
3. Upload every file in this folder (drag and drop on the repo page works), then commit.
4. Repo → **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save.
5. Wait about a minute and visit the URL.

## Add a project

1. Copy `projects/project-template.html` to `projects/short-name.html`.
2. Fill it in. Anything with `class="ph"` is placeholder text. Replace it and delete the `ph` class.
3. Put images in `assets/img/short-name/` and replace each `<div class="slot">…</div>` with
   `<img src="../assets/img/short-name/photo.jpg" alt="What it shows">`.
4. Set the documentation button's `href` to your doc (a Google Doc shared as "anyone with the link can view", a PDF in `docs/`, or a GitHub README).
5. Add a card for it in `projects/index.html`. If it's one of your top 3, add it to `index.html` too.

Image tip: export photos at about 1600 px wide as JPG. Phone photos straight off the camera are 4–8 MB and make the site slow.

## Custom domain (later)

1. Buy the domain from any registrar (Cloudflare, Porkbun, Namecheap).
2. Repo → Settings → Pages → Custom domain → enter `www.yourdomain.com` → Save. GitHub adds a `CNAME` file for you.
3. At your registrar, add DNS records:
   - `CNAME` record: `www` → `yourusername.github.io`
   - `A` records for the bare domain (`@`): `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
4. Once it verifies, check **Enforce HTTPS**.

Check GitHub's "Managing a custom domain for your GitHub Pages site" doc before doing this, in case the IPs have changed.

## Before publishing

- [ ] Replace "Nabu Lally" everywhere (search the folder)
- [ ] Replace `you@example.com` and the LinkedIn/GitHub links
- [ ] Add `assets/resume.pdf`
- [ ] Delete placeholder project cards you aren't using
- [ ] No full source code for graded assignments still being taught; no unpublished club work without permission
