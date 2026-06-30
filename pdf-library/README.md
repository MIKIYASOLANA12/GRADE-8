# Grade 8 Textbook Library — Setup Guide

A simple static webpage that lists links to your PDF textbooks, hosted for free.

## 1. Add your PDFs

Drop your PDF files into the `pdfs/` folder. Keep filenames simple, no spaces:
- `math-grade8.pdf`
- `science-grade8.pdf`
- `english-grade8.pdf`

## 2. Update index.html

Open `index.html` and edit the `<ul class="book-list">` section. For each book add:

```html
<li>
  <a href="pdfs/your-file-name.pdf">Subject — Grade 8</a>
  <span class="filename">your-file-name.pdf</span>
</li>
```

The `href` must exactly match the filename in `/pdfs` (case-sensitive).

## 3. Host it for free on GitHub Pages

1. Create a free GitHub account at github.com if you don't have one.
2. Create a new repository (e.g. `textbook-library`). Make it Public.
3. Upload this whole folder (`index.html` and the `pdfs/` folder) to the repository — either by dragging files into the GitHub web UI, or with git:
   ```
   git init
   git add .
   git commit -m "Initial textbook library"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/textbook-library.git
   git push -u origin main
   ```
4. In the repository, go to **Settings → Pages**.
5. Under "Build and deployment", set **Source** to "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
6. After a minute, GitHub gives you a live URL, usually:
   ```
   https://YOUR-USERNAME.github.io/textbook-library/
   ```
   Each PDF will be reachable at:
   ```
   https://YOUR-USERNAME.github.io/textbook-library/pdfs/math-grade8.pdf
   ```

## 4. Using it with an AI

Paste either the main page link or a direct PDF link into the chat with an AI that has web browsing enabled. Test with a single PDF link first to confirm the AI you're using can actually open and read PDF URLs — not all AI browsing tools can.

## Notes

- GitHub repos have a 1GB soft limit and individual files should stay under 100MB, which is plenty for textbook PDFs.
- Keep the repository public; private repos won't be reachable by an AI's browsing tool.
- If a textbook is copyrighted material you don't have the rights to redistribute, keep the repo private and only use it for your own personal study tools, not public sharing.
