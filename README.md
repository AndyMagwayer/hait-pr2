# hait-pr2

Browser prototype. See [index.html](index.html) for the entry page.

## Preview the fixed-width form on small screens

[`main.css`](main.css) sets `.screen` to 360 × 600 pixels and `.login` to 320 pixels wide, while its container centers the screen using Flexbox. In a narrow viewport, inspect the resulting width and whether the padding and input underline still fit. On a short screen, make sure the lower social controls and submit button remain reachable. The angled background has its own clipped layer, so adjust the form dimensions separately from its decorative shapes.
