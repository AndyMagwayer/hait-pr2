# hait-pr2

Source: [entry page](index.html).

## Verify decorative icon dependencies

The markup in [index.html](index.html) uses Font Awesome `fas` and `fab` classes for the field symbols, arrow and three social links. It links only [main.css](main.css), which imports a text font but not an icon font. Blank icons are therefore not evidence that the form layout failed. For a future reuse, supply a permitted icon resource or visible text alternatives, particularly for the empty social anchors.
