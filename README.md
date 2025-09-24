# Hunar Intern — XSS Fix (Assignment-2)

## Summary
I found an XSS vulnerability where user input was inserted directly into the page using `innerHTML`. This allowed injected `<script>` tags to execute.

## Fix Applied
Replaced unsafe `innerHTML` insertion with `textContent` (or used an escaping function where appropriate). This prevents the browser from parsing user-supplied text as HTML, so scripts cannot execute.

## Test
Payload used: `<script>alert('XSS Attack!');</script>`
- Vulnerable: produced alert popup (see screenshots.pdf).
- Fixed: no alert popup; the payload is displayed as text.

## Files
- `vulnerable.html` — original vulnerable example
- `fixed.html` — patched version using `textContent`
- `screenshots.pdf` — evidence (before & after)
