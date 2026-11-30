YouTube-Style Login Page (Demo)

A single-file HTML demo of a Google/YouTube-style sign-in flow. This is a visual recreation for learning and portfolio purposes — it does not use real YouTube/Google branding, assets, or backend, and it is not a copy of the real sign-in page.

What's included
youtube-login.html — the entire page (HTML, CSS, and JavaScript in one file)
Features
Two-step sign-in flow: enter email/phone first, click Next, then a password field appears (matches how Google account sign-in works, since YouTube logins route through Google)
Floating labels that animate on focus
"Show password" checkbox
"Forgot email?" and "Create account" links (show placeholder messages — not connected to anything)
Basic validation: empty email step, empty password step
Light and dark mode support (follows your system/browser setting)
Responsive layout for mobile screens
How to run it
Save youtube-login.html anywhere on your computer.
Double-click the file. It opens in your default browser.
If it opens in a text editor instead, right-click the file and choose Open with → Chrome / Edge / Firefox.

Alternative: run a local server from the folder containing the file —

python -m http.server 8000

then open http://localhost:8000/youtube-login.html in your browser.

Try it
Type any email or phone number and click Next.
Type any password and click Next again.
You'll see a demo success message after about a second.

Leave either field empty to see the error messages.

This is a demo, not a real login system

The sign-in flow does not check your details against any real account — it only simulates a delay and shows a message. To make it functional, open the <script> section near the bottom of the file and replace this part:

js
// Demo only: replace this timeout with a call to your auth API.
setTimeout(function(){
  ...
}, 900);

with a real request to your backend, for example:

js
fetch('/api/login', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ email: email.value, password: pw.value })
})
  .then(res => res.json())
  .then(data => { /* handle success or failure */ });
Customizing
Colors and fonts are defined as CSS variables near the top of the <style> section (--bg, --brand, --focus, etc.).
The logo mark is a simple inline SVG inside the .logo div — swap it for your own icon if you're using this as a template for a different app.
A note on realism

This page is intentionally a stylized recreation rather than a pixel-perfect clone of Google's real sign-in page. Exact, deceptive replicas of real login pages are commonly used in phishing, so this stays clearly a demo page you can build on for your own projects.
