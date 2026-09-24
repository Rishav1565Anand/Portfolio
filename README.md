# Portfolio

A lightweight, modern developer portfolio website designed to showcase projects, skills, and experience with a clean, high-performance user interface.

## 🚀 High-Level Summary (The 30-Second Elevator Pitch)

"I designed and developed a lightweight, modern developer portfolio using vanilla HTML5, CSS3, and JavaScript (ES6+). The site uses semantic HTML for SEO and accessibility, a custom dark developer aesthetic with CSS Grid and Flexbox for fully responsive layouts, and the modern Intersection Observer API to deliver smooth scroll-triggered fade-in animations and dynamic scrollspy navigation without the performance overhead of traditional scroll listeners. It is hosted directly on GitHub Pages."

## 📁 File Structure & Architecture

The project consists of 3 core files (plus assets like `resume.pdf`):

```text
portfolio/
│
├── index.html       # Semantic skeleton, content, and structure
├── style.css        # Visual design system, layouts (Grid/Flex), animations, responsive queries
├── script.js        # Interactive scroll animations & dynamic navbar highlighting
└── resume.pdf       # Downloadable resume asset
```

### How the files link together:
* **HTML & CSS:** In `index.html`, the CSS is linked inside the `<head>` tag: 
  ```html
  <link rel="stylesheet" href="style.css">
  ```
* **HTML & JavaScript:** The JavaScript file is placed right before the closing `</body>` tag: 
  ```html
  <script src="script.js"></script>
  ```
  Placing the script at the bottom ensures HTML elements are completely parsed into the DOM before JavaScript tries to query them, preventing render-blocking.

## ✨ Key Features & Technical Highlights

* **Semantic HTML5:** Built with SEO best practices and accessibility in mind using proper structure.
* **Modern Layouts:** Fully responsive design crafted using a mix of **CSS Grid** and **Flexbox** without heavy framework dependencies.
* **Intersection Observer API:** Efficiently handles smooth scroll-triggered fade-in animations and a dynamic scrollspy navigation bar, avoiding performance lag from traditional scroll listeners.
* **Dark Developer Aesthetic:** Clean, modern dark-mode user interface designed tailored for software engineers.
* **Asset Integration:** Includes a directly downloadable, clean copy of my professional resume.

## 🛠️ Tech Stack

* **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+)
* **Hosting:** GitHub Pages

## 🌐 Live Demo & Deployment

The portfolio is hosted live via GitHub Pages. You can visit the deployed site here:
👉 **[https://github.io](https://github.io)**

## 🔧 Local Setup & Installation

To run this project locally, follow these simple steps:

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```
2. **Navigate into the directory:**
   ```bash
   cd Portfolio
   ```
3. **Open the project:**
   Simply double-click the `index.html` file to open it in your browser, or run it using a local development server extension (like Live Server in VS Code).
