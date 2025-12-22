Welcome to the eu_cookie_compliance wiki!

For Developers
===============

If you want to conditionally set cookies in your module, there is a javascript 
function provided that returns TRUE if the current user has given his consent:

`Backdrop.eu_cookie_compliance.hasAgreed()`

and for backwards-compatibility, `Drupal.eu_cookie_compliance.hasAgreed()` also works.


Prevent "Consent by clicking" for some links
============================================

The module offers a feature to accept consent by clicking. It may be relevant to
prevent this for certain links. In such cases, the link(s) can be wrapped in an
element with the class "popup-content".
