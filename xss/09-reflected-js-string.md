# Reflected XSS into a JavaScript string with angle brackets encoded

[Lab page](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-html-encoded)

## The bug

My search term is put inside a quoted string in the page's own JavaScript. The site encodes `<` and `>`, but not `'`. My quote ends the string, and `alert(1)` then runs as code.

## How I found it

I searched for `hi` and found it inside a script on the page.

## How to reproduce it

1. Type the payload in the search bar.
2. Search. The alert pops up.

```
'-alert(1)-'
```

## How to fix it

Escape input for JavaScript, not only for HTML, or keep it out of scripts completely.
