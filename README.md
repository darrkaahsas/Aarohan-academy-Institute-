# Aarohan Academy — Complete Coaching Website Demo

A responsive, single-page coaching institute website. The ZIP is prepared for local preview and GitHub Pages.

## Files
- `index.html` — main website entry point (GitHub Pages opens this file automatically).
- `aarohan_academy_coaching_demo.html` — same website under the original demo filename.
- `README.md` — setup and customization guide.

## Website sections
- Sticky navigation with mobile menu
- Hero section with calls to action and editable classroom image
- Four learning-highlight counters (01–04; design elements, not verified statistics)
- Six sample course cards
- About / teaching approach section with editable classroom image
- Three-step learning process
- Enquiry callout
- FAQ accordion
- Contact details and enquiry form
- WhatsApp message draft integration (requires a real number in CONFIG)

## Change the pictures from the website
1. Open `index.html` in Chrome (or publish the site and open it).
2. In the Hero image or About image, tap/click **📷 तस्वीर बदलें**.
3. Choose a picture from your phone gallery or computer.
4. The image preview changes immediately and is saved in that browser on that device.
5. Use **Reset** to restore the sample image.

Image uploads are local to the browser. They do not upload the image to GitHub or change the HTML file. To publish your own permanent images for every visitor, add the image files to the website repository and update the corresponding image `src` in `index.html`.

## Configure WhatsApp and contact details
Open `index.html`, find `QUICK SETUP` near the bottom, and update:
- `whatsappNumber`: country code + number, digits only. Example format: `919876543210`
- `email`: institute email
- `address`: institute address

The enquiry form validates the fields and opens WhatsApp with a pre-filled message. It does not send the message automatically; the visitor presses Send in WhatsApp.

## Publish on GitHub Pages
1. Extract this ZIP.
2. Upload **all three files** (`index.html`, original-name HTML, `README.md`) to the root of your GitHub repository.
3. In repository Settings → Pages, choose Deploy from a branch, select your main branch and `/ (root)`, then Save.
4. Open the published Pages URL. Because `index.html` is at the repository root, the website opens instead of the README.

## Preview locally
Open `index.html` in a modern browser. An internet connection is needed for Google Fonts and the sample Unsplash photos. Image upload, navigation, FAQ, and form validation run in the browser.

## Important demo notes
- Aarohan Academy, course descriptions, email, address, schedule, and sample images are placeholders for demonstration.
- Replace sample content with verified institute information before presenting as a real business website.
- The template does not claim real student counts, results, accreditations, or testimonials.
- WhatsApp requires a correctly configured number and WhatsApp on the visitor's device/browser.

## Image and privacy note
Selected photos are stored in the current browser's local storage on that device. They are not transmitted to this template or automatically published online. Use images you own or have permission to use.

## Technologies
HTML5, CSS3, vanilla JavaScript, Google Fonts, and remote Unsplash sample images.

## License
Demo template for customization and presentation.
