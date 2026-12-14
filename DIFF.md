# What changed

No deploy needed. Reopen `promo/website/index.html` in the editor — the page
should look exactly as before.

- `promo/website/index.html` was a single minified line; it is now indented,
  one element per line, with the prose paragraphs left whole. Markup, text and
  rendering are unchanged (checked element-for-element at desktop and mobile
  widths).
- `promo/website/style.css` is still minified — ask if you want the same
  treatment for it.

Still pending from the previous change: deploy (`./deploy.sh`), then reload the
admin page. The booking form's Data tab has a new **Stream Key** field under
**Stream URL**.
