SHOE TYPE CLASSIFIER

This website uses your Teachable Machine model to classify uploaded shoe pictures.

Recognized classes:
- Soccer Cleat
- Baseball cleat

HOW TO RUN
1. Extract this ZIP file.
2. Open a terminal in the extracted folder.
3. Run: python3 -m http.server 8000
4. Open http://localhost:8000 in your browser.

A local web server is needed because browsers generally block loading model files directly from file:// URLs.
An internet connection is needed to load the TensorFlow.js libraries from the CDN.
