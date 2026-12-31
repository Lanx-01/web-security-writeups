# DOM XSS in document.write using location.search

[Lab page](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink)

## The bug

The page's JavaScript takes the search term from the URL and uses `document.write` to put it inside an image tag. I could close that tag and add my own.

## How I found it

I searched for `hi` and found it twice in Inspect Element: once in the heading and once inside an image tag.

## How to reproduce it

1. Type the payload in the search bar. `">` gets out of the image tag, and the rest is a new tag.
2. Search. The alert pops up.

```
"><svg onload=alert(1)>
```

## How to fix it

Don't pass text from the URL to `document.write`. Build the image with safe DOM methods and URL-encode the value.
