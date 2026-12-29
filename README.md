# hait-pr2

Source: [entry page](index.html).


## Keep login content in front of the angled artwork

[main.css](main.css) gives `.screen__content` relative positioning and z-index 1; `.screen__background` is positioned at z-index 0 and clips the rotated shapes through `clip-path: inset(0 0 0 0)`. If changing decorative shapes, keep the clip on that background layer rather than the content layer. In a local mockup test dummy field entry and a longer submit label after enlarging a shape, to ensure decoration does not intercept clicks.
