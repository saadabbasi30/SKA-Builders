# SKA Builders website
Static HTML/CSS/JS, no build or dependencies required. Upload all files in this folder (except build.py, which is optional) to a GitHub repository. In Settings > Pages choose Deploy from a branch, main, / (root). Open the published URL.

## Before launch
- Configure FORM_ENDPOINT in site.js with your own form provider endpoint (e.g. Formspree), test delivery, and change the contact page's default status and button text to reflect actual submission. Without it, the form only saves a text file locally.
- Replace the architectural concept and gallery placeholder with your own licensed project photos. The logo is a vector approximation of the selected brand, not the original logo asset.
- Confirm service areas, business contact details, contractor license and insurance before adding claims. Add a privacy notice appropriate to your form provider and tracking setup.
- Calculator rates are illustrative; edit calculator.html and site.js to match your actual pricing. No financing, tracking, CRM or appointment service is connected.
- Optional custom domain: configure in GitHub Pages and follow its DNS instructions.

Preview locally by opening index.html or running `python -m http.server 8000`.
