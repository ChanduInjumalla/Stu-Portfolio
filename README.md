# 🎓 Blueudyog Team Portal: Build Your Portfolio

Welcome! This is our team website. The **home page is already done**.
Each of you has **one empty page** in this website. Your task is to turn that page into **your own portfolio**.

---

## 🎯 Your Task (in one line)

> **Build your personal portfolio inside YOUR OWN HTML file, on YOUR OWN branch, and send a Pull Request.**

---

## 👤 Who works on what

| Employee    | Your branch  | Your ONLY file to edit       |
|-------------|--------------|------------------------------|
| Vijay       | `vijay`      | `students/vijay.html`        |
| Swapnakala  | `swapnakala` | `students/swapnakala.html`   |
| Bhaskar     | `bhaskar`    | `students/bhaskar.html`      |
| Chandu      | `chandu`     | `students/chandu.html`       |

---

## 🚫 Rules (please read carefully)

1. ✅ **Work ONLY on your own HTML file.** Example: Vijay edits only `students/vijay.html`.
2. ❌ **Do NOT touch anything else.** Don't change `index.html`, `css/style.css`, `js/main.js`, `README.md`, or anyone else's file.
3. ✅ **Work ONLY on your own branch.** Never commit directly to `main`.
4. ✅ **Keep the navbar** at the top of your page exactly as it is, so the website still works.
5. ✅ **Your own styles and scripts go INSIDE your HTML file.** Use a `<style>` tag in the `<head>` and a `<script>` tag before `</body>`. Do not edit the shared CSS/JS files.
6. ✅ **Images (optional):** put them only in your own folder, `students/images/<your-name>/` (e.g. `students/images/vijay/photo.jpg`). Or use online image links.

> 💡 If everyone follows these rules, nobody's work will clash and merging will be smooth.

---

## 🤖 How you build it is YOUR choice

- You can **code it manually** ✍️
- Or you can **use AI agents / tools** (Claude, ChatGPT, Copilot, Cursor, etc.) 🤖

**Either way is fine.** The only requirement: **the final result must be a proper portfolio**, and it must live inside **your own HTML file**.

---

## 📄 What your portfolio should have

At least these sections (you can add more):

- **About Me:** who you are, a short intro
- **Skills:** languages, tools, technologies you know
- **Projects:** things you've built (title, short description, link)
- **Education:** college, course, year
- **Contact:** email, LinkedIn, GitHub

Make it look clean and professional. Be creative! 🎨

---

## 🛠️ Step-by-step Git commands

### Step 1: One-time setup (skip if already done)

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

### Step 2: Clone the repo

```bash
git clone https://github.com/ChanduInjumalla/Stu-Portfolio.git
cd Stu-Portfolio
```

### Step 3: Create YOUR branch (use your own name)

```bash
git checkout -b vijay
```

### Step 4: Check you are on your branch

```bash
git branch
```

The branch with a `*` is the one you're on. It must be **your name**, not `main`.

### Step 5: Build your portfolio

Open the folder in VS Code and edit **only** `students/<your-name>.html`.
To preview, just open `index.html` in your browser and pick your name from the **Employees** menu.

### Step 6: Save your work and push

```bash
git add students/vijay.html
git commit -m "Build Vijay's portfolio"
git push -u origin vijay
```

> 👉 Use `git add students/<your-name>.html`, not `git add .`, so you never commit other files by mistake.
> If you added images, also run `git add students/images/<your-name>/`.

### Step 7: Open a Pull Request

1. Go to <https://github.com/ChanduInjumalla/Stu-Portfolio>
2. Click **"Compare & pull request"**
3. Set **base: `main`** ← **compare: `your-name`**
4. Write a short description and click **Create pull request**
5. Chandu will review it and merge it ✅

---

## 🔄 Want to make more changes later?

Stay on your branch, edit, then push again. Your Pull Request updates automatically.

```bash
git checkout vijay
git add students/vijay.html
git commit -m "Update projects section"
git push
```

To get the latest changes from `main` (after others' work is merged):

```bash
git checkout main
git pull origin main
git checkout vijay
git merge main
```

---

## ✅ Final checklist before you send your PR

- [ ] I only changed **my own** HTML file (and my own images folder, if any)
- [ ] I am on **my own branch**, not `main`
- [ ] The navbar still works on my page
- [ ] My page has About, Skills, Projects, Education and Contact
- [ ] It looks clean on both laptop and mobile

---

## 📁 Project structure (for reference)

```text
index.html            → Home page              (❌ don't edit)
css/style.css         → Shared styles          (❌ don't edit)
js/main.js            → Navbar / dropdown      (❌ don't edit)
students/
  vijay.html          → Vijay's portfolio      (✅ only Vijay)
  swapnakala.html     → Swapnakala's portfolio (✅ only Swapnakala)
  bhaskar.html        → Bhaskar's portfolio    (✅ only Bhaskar)
  chandu.html         → Chandu's portfolio     (✅ only Chandu)
  images/<your-name>/ → Your images, optional  (✅ only your folder)
```

Any doubts? Ask Chandu before changing anything outside your file. Happy building! 🚀
