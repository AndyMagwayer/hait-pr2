# hait-pr2

Source: [entry page](index.html).

## Keep keyboard focus visible

[main.css](main.css) removes the outline for both `.login__input:focus` and `.login__submit:focus`, relying on border-color changes instead. Test Tab order with dummy values and check that both fields and the submit button have a clearly distinguishable focus state, including against the white/purple panel. A future adaptation can add a distinct `:focus-visible` outline without changing hover.
