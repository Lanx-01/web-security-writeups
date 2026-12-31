# Reflected XSS into HTML with nothing encoded

[Lab page](https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded)

## The bug

The search bar puts whatever I type straight into the page. Nothing is encoded, so the browser treats my text as real HTML.

## How I found it

I searched for `test<xyz>123` and checked the page with Inspect Element. My made-up tag showed up as is, so real tags would work too.

## How to reproduce it

1. Type the payload in the search bar.
2. Search. The alert pops up.

```
<script>alert(1)</script>
```

## How to fix it

HTML-encode the search term before showing it, so `<` becomes `&lt;` and is displayed as text.
