# MoFunCode Portfolio

My personal portfolio showcasing projects, skills, and experience as a Backend Engineer.

**Live Site:** https://mofuncode.github.io

## 🎯 What This Is

A single-page portfolio that's conversational, not generic. Built to showcase real work (starting with NiyyahMatch) in a way that feels authentic and technical.

No templates. No "hired expensive consultants to build this" vibe. Just clean code and honest presentation.

## 🛠️ Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Custom properties, Grid, Flexbox, dark theme
- **Vanilla JavaScript** - No frameworks, just clean JS
- **GitHub Pages** - Free hosting, auto-deploys on push

Why plain HTML/CSS/JS? Fast, simple, easy to maintain. No build step, no dependencies breaking. Just works.

## 📁 Project Structure

```
MoFunCode.github.io/
├── index.html          # Main portfolio page
├── styles.css          # All styling (dark theme, responsive)
├── script.js           # Interactivity (mobile nav, smooth scroll)
├── assets/             # Images, mockups, screenshots
│   ├── mockups/        # UI wireframes and mockups
│   ├── screenshots/    # Swagger docs, API screenshots
│   └── diagrams/       # Architecture diagrams
└── README.md           # This file
```

## 🚀 Local Development

### Prerequisites
- VSCode (or any code editor)
- Live Server extension (for VSCode)
- Git

### Setup

1. **Clone the repo** (you probably already did this):
   ```bash
   git clone https://github.com/MoFunCode/MoFunCode.github.io
   cd MoFunCode.github.io
   ```

2. **Open in VSCode**:
   ```bash
   code .
   ```

3. **Install Live Server extension** (if you haven't):
   - Open VSCode Extensions (Cmd+Shift+X)
   - Search "Live Server"
   - Install by Ritwick Dey

4. **Run locally**:
   - Right-click `index.html`
   - Select "Open with Live Server"
   - Site opens at `http://localhost:5500`

5. **Make changes**:
   - Edit HTML/CSS/JS
   - Changes auto-reload in browser
   - When ready, commit and push

### Deploy

GitHub Pages auto-deploys when you push to `main`. Just:

```bash
git add .
git commit -m "Update portfolio"
git push origin main
```

Wait ~1 minute, then check https://mofuncode.github.io

## ✏️ Customization Guide

### Update Personal Info

1. **Email & LinkedIn** (`index.html`):
   - Search for `mailto:your.email@example.com`
   - Replace with your actual email
   - Update LinkedIn URL (`https://linkedin.com/in/yourprofile`)

2. **Content** - Everything is in `index.html`:
   - Hero section: Your name, tagline
   - Project section: NiyyahMatch details
   - About section: Your story
   - All written conversationally - edit to match your voice

### Add Images

See `assets/README.md` for detailed instructions. Quick version:

1. Add images to appropriate folder:
   - Mockups → `assets/mockups/`
   - Screenshots → `assets/screenshots/`
   - Diagrams → `assets/diagrams/`

2. Replace placeholders in `index.html`:
   ```html
   <!-- Find the placeholder div -->
   <div class="mockup-placeholder">
       <!-- Replace with: -->
       <img src="assets/mockups/your-image.png" alt="Description">
   </div>
   ```

### Change Colors/Theme

All colors are in CSS variables at the top of `styles.css`:

```css
:root {
    --accent-primary: #6366f1;    /* Change these */
    --accent-secondary: #818cf8;
    --bg-primary: #0a0e27;
    /* etc. */
}
```

Change once, updates everywhere.

## 📋 Content Checklist

Before going live, make sure you've:

- [ ] Updated email address
- [ ] Added LinkedIn URL
- [ ] Added GitHub profile link (should already be correct)
- [ ] Added wireframes/mockups to `assets/mockups/`
- [ ] Added Swagger screenshots to `assets/screenshots/`
- [ ] Replaced image placeholders in HTML
- [ ] Updated "About Me" section with your voice
- [ ] Tested mobile responsive view
- [ ] Tested all links work

## 🎨 Design Philosophy

**Conversational over corporate** - Write like you talk. Use "I" and "you". Avoid buzzwords.

**Technical but approachable** - Show code, explain decisions, but don't gatekeep with jargon.

**Authentic over polished** - Real work beats fake perfection. Show what you actually built.

## 🔮 Future Additions

As you build more:

- Add more projects (copy the project section structure)
- Convert to multi-page when you hit 3+ projects
- Add a blog section for technical writeups
- Add Google Analytics to track visitors

## 📄 License

This is your portfolio - do whatever you want with it. No license needed.

---

**Built with intention, not templates.**