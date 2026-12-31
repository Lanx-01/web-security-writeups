# DOM XSS in a jQuery selector using a hashchange event

[Lab page](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-selector-hash-change-event)

## The bug

The home page takes the text after `#` in the URL and passes it to jQuery's `$()` to find the matching post and scroll to it. In old jQuery versions, if that text contains an HTML tag, `$()` creates the tag instead of searching for it.

This only happens when the part after `#` changes while the page is open. The iframe loads the page first, then changes the `#` part itself, so the victim doesn't have to do anything.

## How I found it

I followed a walkthrough for this one. The vulnerable code is in a script on the home page: it runs on the `hashchange` event and puts the text after `#` into `$()`.

## How to reproduce it

1. Open the exploit server and put the payload in the Body, with the lab's own address.
2. Store it, then click View exploit to check that `print()` is called.
3. Click Deliver exploit to victim.

```
<iframe src="https://YOUR-LAB-ID.web-security-academy.net/#" onload="this.src+='<img src=x onerror=print()>'"></iframe>
```

## How to fix it

Update jQuery, and never pass text from the URL to `$()`.
