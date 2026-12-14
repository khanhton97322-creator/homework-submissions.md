# W3C Validation & Code Formatting Report (Session 12)

**Student:** Nguyễn Tôn Khánh - 24070613

## 1. W3C HTML Validator Results (`https://validator.w3.org/`)
| File | Status | Notes |
| :--- | :--- | :--- |
| `project/index.html` | No errors or warnings | Valid `lang="en"`, clean `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`. |
| `project/about.html` | No errors or warnings | Valid heading hierarchy (`h1` -> `h2` -> `h3`) and semantic sections. |
| `project/activities.html` | No errors or warnings | Valid semantic table with `caption`, `thead`, `th scope="col"`, `rowspan`, and `colspan`. |
| `project/media.html` | No errors or warnings | Valid `<video>`, `<audio>` with fallback text, and `<img>` with `alt` text. |
| `project/contact.html` | No errors or warnings | Valid form inputs with unique `id` attributes matching `<label for="...">`. |

## 2. W3C CSS Validator Results (`https://jigsaw.w3.org/css-validator/`)
| File | Status | Notes |
| :--- | :--- | :--- |
| `project/css/style.css` | No errors found (CSS Level 3) | All properties, values, and semicolons verified cleanly. |

## 3. Code Formatting Summary
- Standardized 2-space indentation across all 5 HTML files and `css/style.css`.
- Placed child elements and void elements (`<meta>`, `<link>`, `<img>`, `<input>`, `<source>`) on separate lines.
- Formatted CSS with one property per line, opening brace on the selector line, closing brace on its own line, and blank lines between rule blocks.
- Added section comments (`<!-- Header Section -->`, `<!-- Navigation -->`, `<!-- Main Content -->`, `/* Header Styles */`, `/* Navigation */`).