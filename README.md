# Students Portal

A practice project for learning Git branching as a team.

## Structure
```
index.html          → Home page (navbar: Home + Students dropdown)
css/style.css       → Shared styles
js/main.js          → Dropdown + mobile menu
students/
  vijay.html
  swapnakala.html
  bhaskar.html
  chandu.html
```

## Workflow for each student
```bash
git clone https://github.com/ChanduInjumalla/Stu-Portfolio.git
cd Stu-Portfolio
git checkout -b <your-name>          # e.g. vijay
# edit ONLY students/<your-name>.html
git add .
git commit -m "Build <your-name> page"
git push -u origin <your-name>
```
Then open a Pull Request into `main` on GitHub.

## Run locally
Just open `index.html` in your browser.
