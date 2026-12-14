# 2026-12-06

## 17:52

I've had a business card and a website designed; they are in promo/. Can you reformat index.html to make it easier for me to edit.

**Assistant**

Both files are minified to single lines. I've reformatted `promo/website/index.html` only, keeping markup, text and assets byte-for-byte equivalent.

What changed:

- The head is split one tag per line.
- The hero, contact bar, services, notes and footer each get their own indented block.
- `<li>` items, contact links and the SVG paths are one per line.
- Prose paragraphs stay as one long line each, so you can edit the wording without fighting wrapping.

Nothing was added, removed or renamed. I checked it two ways: the tag/attribute/text sequence is identical to the original, and a headless-browser comparison of every element's position and size is identical at 1280×900 and 390×844.

Note that `promo/website/style.css` is also minified. I left it alone since you asked for `index.html` — say the word and I'll format it the same way, which would make colour and spacing edits much easier too.
