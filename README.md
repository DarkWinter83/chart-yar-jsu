<div align="center">

# 🎓 Chart Yar (چارت یار)
### Interactive University Curriculum & Credit Tracker

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-C8202D?style=for-the-badge&logo=github)](https://darkwinter83.github.io/chart-yar-jsu/)
[![HTML5](https://img.shields.io/badge/HTML5-Single%20File-E34F26?style=for-the-badge&logo=html5&logoColor=white)](#)
[![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-CDN-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](#)
[![Vanilla JS](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](#)

**Chart Yar** is a lightweight, modern, single-file client-side web application for tracking university courses, credits, and academic progress. It comes pre-loaded with the **Computer Engineering curriculum for Jundi-Shapur University of Technology, Dezful (1402, 1403, and 1404 intakes)** and supports importing custom curricula for any major or university via `JSON`.

[View Live Demo](https://darkwinter83.github.io/chart-yar-jsu/) · [Report Bug / Request Feature](https://github.com/DarkWinter83/chart-yar-jsu/issues)

</div>

---

## ✨ Key Features

### 🖥️ 1. Interactive CPU & PCB Semester Map
- Displays semesters as floating hardware chips connected to a central CPU core via **animated 45-degree PCB traces** and SVG pulses.
- Features a rotating dual-layer binary **Magic Ring** behind the central processor and smooth floating physics that dampen on hover.
- Clicking any semester chip smoothly scrolls to and highlights its full course breakdown below, paired with a floating mini-CPU button to jump back to the core at any time.

### 📊 2. Real-Time Academic Progress Dashboard
- Automatically calculates **Passed**, **In-Progress**, **Remaining**, and **Total** credits and courses (supporting fractional units such as `0.75` and `0.25`).
- Multi-segment progress bar with live completion percentages.
- Dedicated **Remaining Credits by Semester** report to streamline course registration planning.

### 🧠 3. Smart Prerequisite & Corequisite Matching
- Automatically matches course prerequisites and corequisites against passed courses, highlighting satisfied requirements in **green with a checkmark (✓)**.
- Intelligently detects credit-threshold prerequisites (e.g., *passing at least 80 credits for Internship* or *100 credits for Final Project*).

### ✏️ 4. Full Curriculum & Course Customization
- **Inline Course Renaming** with one-click reset to the default title.
- **Add Custom Courses** to any semester with theory/practical units, course type, prerequisites, and corequisites.
- **Delete Courses** and perform batch semester actions (*Mark All Passed* / *Clear*).
- Real-time search across course names, types, prerequisites, and corequisites, plus status filters (*All*, *Passed*, *In Progress*, *Remaining*).

### 📥 5. Custom JSON Chart Import + Built-in AI Prompt
- Import any university or major curriculum by uploading a `.json` file or pasting raw JSON.
- Includes a **ready-to-copy AI prompt** to convert chart images or PDFs into compatible JSON, along with a downloadable sample JSON template.

### 💾 6. Auto-Save, Backup & Restore
- Automatically persists all progress, edits, and custom charts in the browser's `localStorage`—no backend or account required.
- Export and restore full backups via **JSON files** or **plain-text backup codes** (ideal for quick mobile-to-desktop transfers).

### 🌗 7. Modern, Responsive RTL Interface
- Built-in **Dark** and **Light** theme toggle with preference persistence.
- Clean RTL layout powered by the **Vazirmatn** Persian typeface, fully responsive across mobile, tablet, and desktop screens.

---

## 🚀 Getting Started

No build steps, bundlers, or package installations are required:

1. Clone or download the repository:

```bash
git clone https://github.com/DarkWinter83/chart-yar-jsu.git
```

2. Open `index.html` directly in your browser.

Or use the hosted version right away:
👉 **[https://darkwinter83.github.io/chart-yar-jsu/](https://darkwinter83.github.io/chart-yar-jsu/)**

---

## 🧩 Custom Chart JSON Format

To add a custom curriculum, prepare a JSON file following this structure and import it via the **Add Chart (افزودن چارت)** button in the navbar:

```json
{
  "title": "برنامه ترم‌بندی مهندسی کامپیوتر ۱۴۰۵",
  "subtitle": "دانشگاه صنعتی جندی شاپور دزفول",
  "semesters": [
    {
      "semester": 1,
      "title": "نیم‌سال اول",
      "courses": [
        {
          "name": "مبانی برنامه‌سازی",
          "theory": 3,
          "practical": 0,
          "type": "الزامی",
          "prereq": "",
          "coreq": "کارگاه برنامه‌سازی"
        }
      ]
    }
  ]
}
```

> **Tip:** Open the **Add Chart** modal inside the app to copy the built-in AI prompt, then paste it alongside a screenshot or PDF of your university curriculum into any AI assistant to generate a valid JSON file automatically.

---

## 🛠️ Tech Stack

- **HTML5 & CSS3** (CSS Custom Properties for theming, keyframe animations)
- **Tailwind CSS** (via CDN)
- **Vanilla JavaScript (ES6+)** (state management, dynamic SVG PCB routing, requestAnimationFrame floating physics)
- **LocalStorage API** (persistent client-side storage)
- **Vazirmatn Font** (Persian typography)

---

## 👨‍💻 Author

Developed for the **Computer Engineering Scientific Association — Jundi-Shapur University of Technology, Dezful (1405–1406)**

- **Designer & Developer:** Yasin Nakhli Sahraei (یاسین نخلی صحرائی)
- **GitHub:** [@DarkWinter83](https://github.com/DarkWinter83)

---

## 📄 License

Free to use, customize, and share for students and university scientific associations. Attribution to the original author is appreciated.
