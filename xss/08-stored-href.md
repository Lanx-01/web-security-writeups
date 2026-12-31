# Stored XSS into an href with double quotes encoded

[Lab page](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-href-attribute-double-quotes-html-encoded)

## The bug

The website I enter with a comment becomes the link on my username. Quotes are encoded, but I don't need them, because an `href` can run JavaScript by itself. It is saved, so it works on anyone who clicks my name.

## How I found it

I posted a comment and saw that clicking my username opened the website I had entered.

## How to reproduce it

1. Post a comment with the payload in the Website field.
2. Click the username above the comment. The alert pops up.

```
javascript:alert(1)
```

## How to fix it

Only accept links that start with `http://` or `https://`.
