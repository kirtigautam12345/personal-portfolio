# Advanced Personal Portfolio

A highly interactive, performant personal portfolio website designed for a Software Engineer (Kirti Gautam). The site leverages advanced CSS techniques including glassmorphism, custom cursors, and scroll-triggered animations via GSAP to deliver a premium, engaging user experience.

## Features

- **Interactive Animations:** Scroll-triggered animations using GSAP and ScrollTrigger for a dynamic browsing experience.
- **Premium UI/UX:** Built with Tailwind CSS, featuring glassmorphism elements, neon borders, and dynamic gradient backgrounds.
- **Custom Cursor:** A custom-built cursor that interacts smoothly with clickable elements across the site.
- **Dynamic Backgrounds:** An interactive particle background powered by Particles.js and animated background blobs.
- **Typing Effect:** Integrated Typed.js for an engaging hero section text animation.
- **Fully Responsive:** Seamless layout adjustments across all device sizes (mobile, tablet, desktop).

## Technology Stack

- **HTML5:** Semantic HTML structure.
- **Tailwind CSS:** Utility-first framework used for rapid UI development and advanced styling.
- **JavaScript (Vanilla):** For custom logic, cursor movement, and interaction handling.
- **GSAP (GreenSock):** For high-performance scroll and reveal animations.
- **Particles.js:** For the lightweight interactive particle background.
- **Typed.js:** For the typing text effect in the hero section.
- **FontAwesome:** For scalable vector icons.

## Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd portfolio
   ```

2. **Install Dependencies:**
   Since Tailwind CSS is used via npm (and compiled to `dist/output.css`), install the required dev dependencies:
   ```bash
   npm install
   ```

3. **Compile Tailwind CSS:**
   To build the CSS for production, run:
   ```bash
   npm run build:css
   ```
   *To watch for changes during development, run:*
   ```bash
   npm run watch:css
   ```

4. **Run the Application:**
   Simply open the `index.html` file in your preferred web browser, or use an extension like Live Server in VS Code to run it locally.

## Project Structure

```
portfolio/
├── src/
│   └── input.css         # Tailwind input CSS file
├── dist/
│   └── output.css        # Compiled Tailwind CSS (generated)
├── assets/               # Images and other static assets
├── index.html            # Main HTML file containing structure and scripts
├── tailwind.config.js    # Tailwind configuration file
├── package.json          # Project metadata and scripts
└── README.md             # This file
```

## Customization

To customize the portfolio for your own use:
- Update the text content, name, and links in `index.html`.
- Replace `Image.jpg` with your own profile picture.
- Modify the `tailwind.config.js` or `src/input.css` if you want to change the core color themes or add custom utilities.
- Adjust the GSAP animation parameters in the script tag at the bottom of `index.html`.
