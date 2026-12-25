# hait-pr2

A static login-screen styling experiment. [Open index.html](index.html).

## Prototype boundary

The form in `index.html` has no authentication endpoint, method override or submit handler. The username and password controls lack `name` attributes, so their values are not serialized as form fields by normal browser submission. The button is a default submit button; the social links point to `#`, not sign-in providers. Test layout using dummy values only. Real sign-in would require a secure server-side flow and actual named controls; no account integration is shipped here.
