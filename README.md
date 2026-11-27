Mise en Place

A browser-based ingredient scanner, basket manager, and recipe finder. Point a camera at ingredients, count what is in front of you, adjust quantities by hand if needed, and pull matching recipes from TheMealDB.

What It Does

Camera counting: Uses OWL-ViT (Xenova/owlvit-base-patch32) for zero-shot object detection, foreground blob fallback when boxes are sparse, and CLIP (Xenova/clip-vit-base-patch32) to classify cropped items. Draws bounding boxes on the snapshot so you can see what got picked up, and lets you tap the photo to go back to the live feed.

Ingredient basket: Tracks counts per item, supports quick manual entry (including typing things like 3 eggs or garlic), lets you step quantities up or down, and gives you an inline edit mode for typing exact numbers.

Recipe matching: Queries TheMealDB by the ingredients in your basket, ranks matches by how many basket items they use, and lets you switch between allowing extra ingredients or filtering down to basket items plus basic pantry staples (water, salt, pepper, common oils, vinegars, dried spices, and herb garnishes).

Responsive layout: Adapts from small phones to wide desktop screens, with bottom-anchored primary actions on mobile and a floating glass tab dock below 860px.

Running It Locally or on a Phone

Because browsers block camera access (getUserMedia) on file:// URLs and plain http:// non-localhost addresses, serve the HTML file over HTTPS or localhost.

Local development

Serve the folder with any static server, such as Python:

python3 -m http.server 8000


Then open http://localhost:8000 in your browser.

Getting it on a phone

Host the HTML file on an HTTPS static host such as GitHub Pages or Netlify Drop (renaming it to index.html makes hosting straightforward).

Open the HTTPS URL in Safari on iOS or Chrome on Android and grant camera permission.

Wait for the status indicator in the top bar to switch from Loading to Ready. The first run downloads the vision models into browser cache, so Wi-Fi is faster than cellular.

Optionally add it to your home screen via Share > Add to Home Screen (iOS) or the browser menu / top Install button (Android).

Limitations and Notes

Vision models run client-side in the browser via @xenova/transformers, so initial download size and inference speed depend on your device and connection.

Recipe results come from TheMealDB's public API and depend on an active internet connection and how ingredient names match between the scanner labels and recipe entries.

No backend server or build step is required; everything runs from a single HTML file.
