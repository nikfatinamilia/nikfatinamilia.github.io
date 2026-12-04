# Nik Fatin Amilia — Portfolio

A single-file portfolio site (`index.html`) that hosts for free on GitHub Pages and lists my latest public GitHub repositories automatically.

## Publish it on GitHub Pages (about 5 minutes)

1. **Create the repository**
   On GitHub, click **New repository** and name it exactly `YOUR-USERNAME.github.io`
   (for example `nikfatin.github.io`). Make it **Public**.

2. **Upload the files**
   In the new repo, click **Add file → Upload files**, drag in `index.html` and `README.md`, then **Commit changes**.

   Or, with Git:
   ```bash
   git clone https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
   cd YOUR-USERNAME.github.io
   # copy index.html and README.md into this folder
   git add .
   git commit -m "Add portfolio"
   git push
   ```

3. **Turn on Pages**
   Go to **Settings → Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**, Branch to **main** and folder to **/ (root)**, then **Save**.

4. **Visit the site**
   After a minute or two it's live at `https://YOUR-USERNAME.github.io`.

## The GitHub section

When the site runs at `YOUR-USERNAME.github.io`, it works out your username from the address and shows your 6 most recently updated public repos (forks are skipped).
If you host it under a different name or domain, open `index.html`, scroll to the bottom and set:

```js
const GITHUB_USERNAME = "your-username";
```

Tips so the repos look good on the site:
- Add a one-line **description** to each repo (the ⚙️ next to *About* on the repo page).
- Pin your best Laravel projects and keep them public.

## Editing

- **Text:** everything is plain HTML in `index.html`. Search for the section (`id="experience"`, `id="projects"`, etc.) and edit.
- **Colours:** change the variables at the top of the `<style>` block (`--accent` is the teal).
- **Dark mode** follows the visitor's system setting automatically.
