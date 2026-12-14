Heart Flow Atlas
================

Files
  index.html  page structure
  style.css   all styles (light and dark themes)
  app.js      3D heart, blood flow, ECG, conditions and quiz

How to open
  Double-click index.html. It needs an internet connection the first time
  because it loads three.js r128 and the Google Fonts from a CDN.

Offline use
  Download https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js
  into this folder, then in index.html change the three.js script src to
  "three.min.js".


Whole-body start view
The page now opens on a whole body with a beating heart at about true size next to the lungs, liver, stomach, kidneys, intestines and brain. Click the heart to open the detailed model. Use the Whole body button (or Escape) to go back. Organs are simple shapes at approximate adult positions.

Body picture: the whole-body view uses a flat anatomy illustration (embedded inside app.js as a base64 WebP). Check the licence of that picture and add a credit line before sharing.
