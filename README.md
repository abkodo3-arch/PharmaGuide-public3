# PharmaGuide v34 — Analytics Ready

Based on v33. Adds privacy-conscious GA4 analytics hooks and event tracking.

## Activate analytics
1. Create a Google Analytics 4 Web data stream and copy its Measurement ID (G-...).
2. In `index.html`, set `window.PHARMAGUIDE_GA_ID = 'G-XXXXXXXXXX';`.
3. Deploy the updated app.

Tracked examples: page views, UI clicks, system/disease/tool selections, and form field changes. Do not send patient names, prescription images, OCR text, or other sensitive medical content as analytics parameters.
