# Odin Recipes

A multi-page recipe website built for **ITE 10 – Practical Exercise 5: HTML Development**, based on the
[Odin Recipes project](https://www.theodinproject.com/lessons/foundations-recipes) from The Odin Project Foundations course.

**Live site:** https://victoriarichancheta.github.io/odin-recipes/

## Pages

| Page | File |
| --- | --- |
| Homepage (recipe list and comparison table) | `index.html` |
| Tini's Mac and Cheese | `recipes/mac-and-cheese.html` |
| Banana Cake | `recipes/banana-cake.html` |
| Perfect Chocolate Chip Cookies (includes captioned video) | `recipes/chocolate-chip-cookies.html` |
| Feedback form | `feedback.html` |
| Form confirmation | `thank-you.html` |

## Features required by the class

- **Semantic HTML:** `header`, `nav`, `main`, `article`, `section`, `figure`, `figcaption`, `footer`
- **Table:** recipe comparison table on the homepage and a details table on every recipe page (`caption`, `thead`, `th scope`)
- **Feedback form:** labels, fieldsets, required fields, email validation, radio buttons, checkbox, select and textarea
- **Multimedia:** recipe images and an MP4 how-to video with a WebVTT captions track and a written transcript
- **Accessibility:** `lang` attribute, descriptive `alt` text, skip link, `aria-current` on the active nav link, visible focus outlines, captions

## Credits

- All recipe illustrations (`images/*.svg`) and the how-to video (`media/`) were made for this project.
- The mac and cheese page is inspired by food creator Tini Younger's baked mac and cheese, and the cookie page by Tasty's "perfect chocolate chip cookie". The recipe text on both pages is an original, simplified version, not copied.
- Pages are generated from one template during development so the navigation stays identical; the published HTML files are plain static HTML.
- AI assistance: this project was built with help from Claude (Anthropic), as acknowledged in the PE5 report.
