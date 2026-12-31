# Reflected XSS into an attribute with angle brackets encoded

[Lab page](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-attribute-angle-brackets-html-encoded)

## The bug

My search term is put inside the search box's `value="..."`. The site encodes `<` and `>`, so I can't add a new tag. It doesn't encode `"`, so I can close the value and add a new attribute to the same tag.

## How I found it

I searched for `hi`. It showed up inside the search box's `value="hi"`, so I tried to get out of the quotes.

## How to reproduce it

1. Type the payload in the search bar and search.
2. Move the mouse over the search box. The alert pops up.

```
"onmouseover="alert(1)
```

## How to fix it

Encode quotes as well as angle brackets when input goes inside an attribute.
