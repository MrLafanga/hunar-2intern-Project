Hunar Intern — XSS Assignment Submission

1) What I found:
- The page was vulnerable to reflected XSS because it inserted user input into the page using innerHTML.

2) How I tested:
- Payload used (vulnerable proof): <img src=x onerror=alert('XSS')>
  - Result: An alert popup appeared when the payload was rendered (see popup screenshot).

3) How I fixed it:
- I replaced unsafe DOM insertion (innerHTML) with safe insertion using textContent:
  document.getElementById('output').textContent = "User says: " + userInput;
  This treats the input as plain text so any <script> tags will not run.

4) Files included:
- vulnerable.html — original vulnerable file
- fixed.html — patched safe file
- screenshots.pdf — before (popup) and after (no popup) evidence
Student: SHYAM
Date: 24-09-2025
