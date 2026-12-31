# DOM XSS in a jQuery href using location.search

[Lab page](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-href-attribute-sink)

## The bug

On the feedback page, jQuery takes `returnPath` from the URL and makes it the Back link's `href`. An `href` can run JavaScript if it starts with `javascript:`.

## How I found it

I opened Submit feedback and changed `returnPath` in the URL to `/abcd3`. In Inspect Element, the Back link had become `<a id="backLink" href="/abcd3">Back</a>`, so I controlled the link.

## How to reproduce it

1. On the feedback page, set `returnPath` in the URL to the payload and load the page.
2. Click Back. The alert shows the cookie.

```
/feedback?returnPath=javascript:alert(document.cookie)
```

## How to fix it

Only allow known, relative paths in `returnPath`.
