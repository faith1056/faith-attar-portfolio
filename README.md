# Faith Abbah Attar - Portfolio

A static portfolio website (HTML, CSS, JavaScript). No build step and no dependencies.

## Files
- `index.html` - page content
- `style.css` - styling
- `script.js` - mobile menu and automatic footer year

## Run locally (terminal)
    cd my-portfolio
    python3 -m http.server 8000
Then open http://localhost:8000 in your browser. You can also just double-click `index.html`.

## Publish with GitHub Pages (terminal, from inside the my-portfolio folder)
1. Create an empty public repository on GitHub named `faith-attar-portfolio` (or `faith1056.github.io` for the shorter address https://faith1056.github.io).
2. Run:

        git init
        git add .
        git commit -m "Add portfolio website"
        git branch -M main
        git remote add origin https://github.com/faith1056/faith-attar-portfolio.git
        git push -u origin main

3. On GitHub: repository Settings > Pages > Source: "Deploy from a branch" > Branch: `main`, folder `/ (root)` > Save.
4. After a minute or two the site is live at https://faith1056.github.io/faith-attar-portfolio/

## Maintaining the portfolio
- Add each new project as a card in the Projects section of `index.html` (copy an existing card).
- Describe only what the project really does; check the README before writing.
- Move skills from "Still learning" to "Currently using" only when you use them in real work.
- Add real screenshots only of your own running projects.
- Re-check that every GitHub link still opens.
