# DOM XSS in innerHTML using location.search

[Lab page](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-innerhtml-sink)

## The bug

The page's JavaScript puts the search term into the page with `innerHTML`. Script tags added this way don't run, but event handlers do. The image `1` doesn't exist, so it fails to load and `onerror` runs.

## How I found it

I searched for `hi`. It showed up in the search results message on the page, so I tried an image tag there.

## How to reproduce it

1. Type the payload in the search bar.
2. Search. The image fails to load and the alert pops up.

```
<img src=1 onerror=alert(1)>
```

## How to fix it

Use `textContent` instead of `innerHTML`, so input is always treated as text.
