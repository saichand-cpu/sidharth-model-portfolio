# SIDHARTH — Model Portfolio

A responsive, multi-page editorial model portfolio built with HTML, CSS and JavaScript and hosted free on GitHub Pages.

## Live website

- Main portfolio: https://saichand-cpu.github.io/sidharth-model-portfolio/
- Editorial gallery: https://saichand-cpu.github.io/sidharth-model-portfolio/editorial.html
- Model profile: https://saichand-cpu.github.io/sidharth-model-portfolio/profile.html
- Casting card (print / save as PDF): https://saichand-cpu.github.io/sidharth-model-portfolio/casting.html
- Bookings and contact: https://saichand-cpu.github.io/sidharth-model-portfolio/contact.html
- Photo admin helper: https://saichand-cpu.github.io/sidharth-model-portfolio/admin.html

## Repository and hosting setup

- Repository: https://github.com/saichand-cpu/sidharth-model-portfolio
- Visibility: Public
- Default branch: `main`
- Hosting: GitHub Pages
- Build source: Deploy from a branch
- Branch: `main`
- Folder: `/(root)`

To check or enable Pages: open **Settings → Pages → Build and deployment**. Select **Deploy from a branch**, choose `main` and `/(root)`, then Save. GitHub automatically republishes after commits; allow a few minutes for changes to appear.

## Pages and features

| File | Purpose |
|---|---|
| `index.html` | Main landing page, animated sections, responsive navigation, filtered portfolio grid and local gallery arrangement/photo preview |
| `editorial.html` | Editorial gallery |
| `profile.html` | Model introduction and profile |
| `casting.html` | Printable casting card with Print / Save as PDF |
| `contact.html` | Booking enquiry information |
| `admin.html` | Local photo preview and shortcut to GitHub image upload |
| `sitemap.xml` | Search-engine sitemap |
| `robots.txt` | Search crawler instructions |

## Upload Sidharth's photographs

The main page and profile are configured to look for these image paths:

- `images/sidharth-01.webp` — main hero and casting card
- `images/sidharth-02.webp` — secondary portrait

1. Open the GitHub image upload page: https://github.com/saichand-cpu/sidharth-model-portfolio/upload/main/images
2. Sign in to GitHub.
3. Upload the two approved photographs into the `images` folder.
4. Use the exact filenames above, including the `.webp` extension. If the original photos are JPG/PNG, either convert them to WebP or use their actual extension and update the image paths in the HTML pages.
5. Commit the upload to `main`.
6. Wait a few minutes, then refresh the live site.

For more photographs, upload additional files into `images/` and update the gallery markup in `index.html` and `editorial.html` with their exact paths.

## Complete the model information before public promotion

Replace any draft or unconfirmed details with Sidharth's approved information:

- Verified height, chest, waist, shoe size and other casting measurements
- City/base and travel availability
- Short biography, experience and professional credits
- Booking email and approved social media links
- Approved photos and photo credits

Do not publish placeholder contact details or unverified measurements. Check the contact section in `index.html` and `contact.html` before launch.

## Important hosting and admin limitations

GitHub Pages is static hosting. The Admin Studio currently provides browser-only photo previews and a shortcut to GitHub's upload screen; it does **not** provide a secure login, private admin area, permanent in-page uploads, database, enquiry inbox or content-management system. Dragging files into the preview does not publish them.

Permanent in-site uploads, protected admin access and saved booking enquiries require a backend and secure authentication/storage service. Do not put GitHub personal access tokens or secret API keys in public HTML/JavaScript.

## Basic maintenance

1. Keep approved original photos backed up.
2. Upload new assets through the GitHub repository.
3. Edit the relevant HTML files and commit changes to `main`.
4. Test every page on desktop and mobile after publishing.
5. Keep contact details and measurements current.
