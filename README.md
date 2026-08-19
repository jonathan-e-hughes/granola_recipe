# Katie's Granola

A small static web page for Katie's granola recipe. The recipe source is
`Granola.docx`, and the page uses `Granola.jpg` as the hero image.

Open `index.html` in a browser to view the page locally.

## Files

- `index.html` - recipe page
- `styles.css` - page styling and print layout
- `Granola.jpg` - recipe photo
- `Granola.docx` - original recipe notes
- `.github/workflows/pages.yml` - GitHub Pages deployment workflow
- `.nojekyll` - tells GitHub Pages to serve the files directly

## Publish With GitHub Pages

1. Create a new empty repository on GitHub, for example `granola_recipe`.
2. From this folder, initialize and push the repository:

   ```powershell
   cd "D:\Dropbox\Recipes\Katie's Granola"
   git init
   git add index.html styles.css Granola.jpg Granola.docx README.md .github/workflows/pages.yml .nojekyll
   git commit -m "Create granola recipe page"
   git branch -M main
   git remote add origin https://github.com/jonathan-e-hughes/granola_recipe.git
   git push -u origin main
   ```

3. In the GitHub repository, go to Settings, then Pages.
4. Under Build and deployment, choose `GitHub Actions`.
5. In the Actions tab, wait for `Deploy to GitHub Pages` to finish.

The published page will usually be available at:

```text
https://jonathan-e-hughes.github.io/granola_recipe/
```
