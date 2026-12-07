# Cereal vs. Soup: The Trial

A courtroom page that tries to settle the question once and for all: is cereal soup? Built for Hack Club with plain HTML and CSS. No JavaScript.

Live site: (https://innovatediab-gallery.dino.icu/Cereal-v-soup/)

## What's on the page

- The charges, with arguments from the prosecution and the defense
- Three witnesses: Milk, the Spoon and Tomato Soup
- Exhibits A to C that open and close
- A scorecard table comparing cereal and tomato soup
- The judge's verdict

## HTML and CSS features used
HTML
- `<nav>` with in-page `<a>` links
- `<img>` with alt text (a bowl drawn as an SVG)
- `<blockquote>` for witness testimony
- `<details>` and `<summary>` for the exhibits
- `<table>` with a `<caption>` and `scope` attributes
- `<ol>`, `<mark>`, `<small>` and `<footer>`

CSS
- Custom properties for the color palette
- Flexbox for the hero section
- Grid for the two-column arguments and the three witness cards
- `linear-gradient` backgrounds
- `::before` pseudo-element for the quote marks
- `:hover` transitions
- A media query function so it works on phones


## Files

```
index.html   the page
style.css    all the styling
bowl.svg     the cereal bowl image
```


## Credits

Made by Aditya Jain. **No real soup or cereal was harmed.** :)
