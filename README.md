# 🚀 AstroVerse — JavaScript Space Explorer

A one-page, space-themed website that takes visitors on a trip through the cosmos. 🪐 Browse the planets of the Solar System, famous space missions and a galaxy gallery, watch the stats count up and read a new space fact every few seconds.

Plain **HTML, CSS and JavaScript**. No build step, no dependencies. ⚡

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-%23F7DF1C.svg?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="MIT License">
</p>

## 📚 Table of Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [🧭 Page Sections](#-page-sections)
- [🚀 Getting Started](#-getting-started)
- [✏️ Editing the Content](#️-editing-the-content)
- [🗂 Structure](#-structure)
- [🛠 Tech Stack](#-tech-stack)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Connect with Me](#-connect-with-me)

## ✨ Features

- 🌌 **Animated star field:** a fixed background of stars that slowly drifts upward, with a shooting star every 2.5 seconds.
- 🪐 **Glowing hero planet:** a rotating neon planet next to the "Explore The Universe" headline, which fades in on load. The planet follows the mouse with a light parallax.
- 🔘 **Working buttons:** "Explore" and "Start Journey" scroll to the planets, "Watch Mission" to the missions, each with a ripple on click.
- 📊 **Counting stats:** 8 planets, 200+ missions, 1000+ discoveries and a 13.8B-year-old universe count up when the page opens.
- 🌍 **Solar System cards:** six planets with real NASA images, short descriptions and a lift + zoom effect on hover.
- 🛰 **Featured missions:** Apollo 11, Voyager 1 and Artemis.
- 🖼 **Galaxy gallery:** large lazy-loaded image cards with a caption overlay, a zoom and a neon glow on hover.
- 💡 **Rotating space facts:** ten facts, a new one every 4 seconds.
- 🎬 **Scroll reveal:** cards slide up and fade in as they enter the screen.
- 🧭 **Active menu link:** the header highlights the section you are reading.
- 💫 **Cursor glow:** a soft light follows the mouse on desktop (skipped on touch screens).
- 🧊 **Glassmorphism:** translucent, blurred cards and a blurred sticky header.
- 📱 **Responsive:** the grids collapse to two and then one column on tablets and phones.

## 📸 Screenshots

### 🖥 Desktop

| Hero | Stats |
|---|---|
| ![Hero section](screenshots/desktop-hero.webp) | ![Stats cards](screenshots/desktop-stats.webp) |

| Solar System | Featured missions |
|---|---|
| ![Solar System planet cards](screenshots/desktop-planets.webp) | ![Featured missions](screenshots/desktop-missions.webp) |

| Galaxy gallery (hover) | Space fact |
|---|---|
| ![Galaxy gallery with a hovered card](screenshots/desktop-gallery-hover.webp) | ![Rotating space fact](screenshots/desktop-facts.webp) |

| Footer |
|---|
| ![Footer](screenshots/desktop-footer.webp) |

<details>
<summary>📜 Full page</summary>

![Full page, part 1](screenshots/desktop-full-1.webp)
![Full page, part 2](screenshots/desktop-full-2.webp)

</details>

### 📱 Mobile (390 px)

| Hero | Planets | Gallery | Footer |
|---|---|---|---|
| ![Mobile hero](screenshots/mobile-hero.webp) | ![Mobile planets](screenshots/mobile-planets.webp) | ![Mobile gallery](screenshots/mobile-gallery.webp) | ![Mobile footer](screenshots/mobile-footer.webp) |

## 🧭 Page Sections

1. 🏠 **Hero:** tagline, headline, two buttons and the glowing planet.
2. 📊 **Stats:** four animated counters.
3. 🌍 **Solar System:** Mercury, Venus, Earth, Mars, Jupiter and Saturn.
4. 🛰 **Missions:** three landmark missions.
5. 🖼 **Galaxy Gallery:** Milky Way, Andromeda, Black Hole and Nebula.
6. 💡 **Space Fact:** a fact box that changes every 4 seconds.
7. 📬 **Footer:** about text, section links, NASA links and my social profiles.

The header links jump to each section with smooth scrolling.

## 🚀 Getting Started

```bash
git clone https://github.com/Iqbolshoh/javascript-space-explorer.git
cd javascript-space-explorer
```

Then open `index.html` in your browser, or serve the folder locally:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

🌐 An internet connection is needed for the Google Fonts and the planet and gallery images.

## ✏️ Editing the Content

- 💡 **Facts:** edit the `facts` array at the top of `script.js`.
- 🌍 **Planets, missions, gallery:** each card is a plain block in `index.html`; copy one to add more.
- 🎨 **Colours:** change the CSS variables in `:root` at the top of `style.css` (`--primary`, `--secondary`, `--bg` …).

## 🗂 Structure

```text
javascript-space-explorer/
├── index.html      # page markup: header, sections, footer
├── style.css       # theme, layout, animations, responsive rules
├── script.js       # facts, counters, scroll reveal and other effects
├── screenshots/    # README screenshots (WebP)
├── LICENSE
└── README.md
```

## 🛠 Tech Stack

- 🧱 **HTML5:** semantic sections and anchor navigation.
- 🎨 **CSS3:** Grid, Flexbox, gradients, keyframe animations, `backdrop-filter`, media queries.
- ⚙️ **Vanilla JavaScript:** `IntersectionObserver`, `requestAnimationFrame`, the Web Animations API, timers.
- 🔤 **Google Fonts:** Orbitron and Poppins.

## 🤝 Contributing

Ideas and fixes are welcome! 🙌

1. 🍴 Fork the repository.
2. 🌿 Create a branch: `git checkout -b feature/my-idea`.
3. 💾 Commit your change: `git commit -m "Add my idea"`.
4. 🚀 Push and open a pull request.

Some ideas: a planet details modal, the remaining planets (Uranus and Neptune), data from the NASA API, a space quiz.

## 📄 License

This project is released under the [MIT License](LICENSE).

## 📬 Connect with Me

💬 I love meeting new people and discussing tech, business, and creative ideas. Let's connect! You can reach me on these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
