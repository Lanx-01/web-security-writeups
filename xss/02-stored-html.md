# Stored XSS into HTML with nothing encoded

[Lab page](https://portswigger.net/web-security/cross-site-scripting/stored/lab-html-context-nothing-encoded)

## The bug

Blog comments are saved and shown without encoding. The script is stored on the site, so it runs for everyone who opens the post, not just me.

## How I found it

The comment box takes my text and shows it on the blog post, so I tried a script tag there.

## How to reproduce it

1. Open a blog post and put the payload in the comment box.
2. Fill in the other fields and post it.
3. Go back to the post. The alert pops up.

```
<script>alert(1)</script>
```

## How to fix it

HTML-encode comments whenever they are shown.
