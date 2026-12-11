<div align="center">

# 🐍 Snake

### A retro phone-LCD take on the classic game

*One HTML file. No libraries. No build step. Just play.*

![HTML5](https://img.shields.io/badge/HTML5-243016?style=for-the-badge&logo=html5&logoColor=9bb36a)
![CSS3](https://img.shields.io/badge/CSS3-243016?style=for-the-badge&logo=css3&logoColor=9bb36a)
![JavaScript](https://img.shields.io/badge/JavaScript-243016?style=for-the-badge&logo=javascript&logoColor=9bb36a)

**[▶ Play Now](https://YOUR_USERNAME.github.io/REPO_NAME/)**

</div>

---

## ✨ About

Snake brings back the feel of an old green-screen phone. The board is drawn on a canvas with soft LCD tones, chunky pixel type, and a blinking diamond for food. It runs entirely in your browser from a single `index.html`, so you can open it, host it, or fork it in seconds.

## 🎮 Controls

| Action  | ⌨️ Keyboard             | 📱 Phone                 |
|---------|-------------------------|--------------------------|
| Move    | Arrow keys or `WASD`    | Swipe on board or d-pad  |
| Pause   | `Space` or `P`          | Tap the board            |
| Restart | `Space` after game over | Tap the board            |

## 🌿 Features

- 🟩 Nokia-inspired LCD look with a pixel font
- ⚡ Speeds up every time you eat
- 🏆 Best score saved in your browser
- 📱 Works on desktop and mobile, with swipe and on-screen d-pad
- 🌗 Light and dark page themes that follow your system
- ⏸️ Auto-pauses when you switch tabs
- 🪶 Tiny: a single file with zero dependencies

## 🚀 Run It

**Locally**

```bash
git clone https://github.com/YOUR_USERNAME/REPO_NAME.git
cd REPO_NAME
```

Then open `index.html` in any modern browser.

**On GitHub Pages (free hosting)**

1. Go to **Settings → Pages**
2. Under **Build and deployment**, choose **Deploy from a branch**
3. Select `main` and `/ (root)`, then click **Save**
4. Your game goes live at `https://YOUR_USERNAME.github.io/REPO_NAME/`

## 🧩 How It Works

- **Canvas rendering:** every frame redraws the grid, snake, food and overlays.
- **Fixed-step game loop:** the snake moves on a timer that shortens as your score grows, so the game stays smooth on any screen.
- **Input queue:** quick key presses are queued, so fast turns never get lost and you can't reverse into yourself.

## 🛠️ Ideas for Next

- [ ] Sound effects
- [ ] Obstacles and levels
- [ ] Amber and blue LCD themes
- [ ] Wrap-around walls mode

## 👤 Author

Created with 💚 by **Ashish**

If you enjoyed the game, leave a ⭐ on the repo!
