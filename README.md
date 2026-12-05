# Tasty Bites Restaurant Order System

> A browser based restaurant menu and order calculator for adding food items, applying tax, and reviewing an order total.

![HTML5](https://img.shields.io/badge/HTML5-markup-orange)
![CSS3](https://img.shields.io/badge/CSS3-styles-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-yellow)

---

## Table of Contents

1. [Overview](#overview)
2. [Demo](#demo)
3. [Tech Stack](#tech-stack)
4. [Getting Started](#getting-started)
5. [Project Structure](#project-structure)
6. [How It Works](#how-it-works)
7. [Browser Support](#browser-support)
8. [Credits](#credits)

---

## Overview

Tasty Bites is a small, client-side restaurant ordering demo. It renders a menu of 12 items and lets visitors add or remove quantities, view the current order, optionally add a tax rate, calculate the total, and clear or process the order. Processing an order displays a browser confirmation; the project does not submit orders to a server.

## Demo

Open the [live GitHub Pages demo](https://logwithjo.github.io/bookish-couscous/).

## Tech Stack

- HTML5 for page structure
- CSS3 and Tailwind CSS via the Tailwind CDN for presentation
- Vanilla JavaScript for menu rendering and order calculations
- Font Awesome styles and webfonts for icons, plus Google Fonts and Material Symbols

## Getting Started

No build step or package installation is required. Clone the repository and serve its root directory with any static file server. For example, with Python:

```sh
git clone https://github.com/LogWithJo/bookish-couscous.git
cd bookish-couscous
python3 -m http.server 8000
```

Then visit <http://localhost:8000>. The page loads Tailwind, Google Fonts, Material Symbols, and menu photographs from external URLs, so those resources require an internet connection.

## Project Structure

```text
.
├── index.html       # Page markup, menu data, and menu rendering
├── main.js          # Cart state, quantity updates, tax, and totals
├── css/
│   ├── all.min.css  # Locally bundled Font Awesome styles
│   └── style.css    # Additional stylesheet
├── images/          # Image and icon assets
├── webfonts/        # Locally bundled Font Awesome fonts
└── resources/       # Design references and alternate HTML mockups
```

The project keeps the single page and its menu rendering in `index.html`, with cart and calculation behavior in `main.js`. Static assets live in `images/` and `webfonts/`; design references are stored under `resources/`.

## How It Works

- Menu items and their displayed prices are defined in `index.html`.
- `main.js` keeps the order and item counts in in-memory JavaScript arrays. Reloading the page resets the order.
- The tax checkbox reveals a percentage field; the total updates as items or the tax rate change.
- **Process order** shows a browser alert with the current total. **Clear cart** asks for confirmation before removing all items.

## Browser Support

The project does not declare a browser support matrix. It uses standard HTML, CSS, and JavaScript features and is intended for modern browsers with JavaScript enabled.

## Credits

Created as a learning project. The page uses Tailwind CSS from its CDN, Google Fonts, Material Symbols, Font Awesome assets, and externally hosted menu images.
