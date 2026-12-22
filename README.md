# College Anna Guide – Official Website

A responsive five-page website built with semantic HTML5, CSS3 and Vanilla JavaScript. The supplied College Anna Guide logo and the uploaded 32.6-second video are included as assets.

## Project structure

```text
college-anna-guide/
├── index.html                 # Home
├── services.html              # Our Admission Services
├── reviews.html               # Reviews & Questions
├── about.html                 # About Us
├── contact.html               # Contact Us
├── admin.html                 # Private moderation interface
├── css/style.css
├── js/main.js
├── js/forms.js
├── js/reviews.js
├── js/admin.js
├── images/college-anna-guide-logo.webp
├── assets/college-anna-guide-intro.mp4
├── api/                       # Optional production PHP API
└── data/                      # SQLite database created at runtime
```

## Run locally

For a visual/static preview, open `index.html` in a browser. Navigation, responsive menu, video playback, email links, and WhatsApp enquiry links work without a backend. Contact form opens WhatsApp with a pre-filled message; the visitor reviews and sends it in WhatsApp.

For review/question submissions and moderation, run on a PHP 8.1+ web server with PDO_SQLite and mbstring enabled:

```bash
cd college-anna-guide
export ADMIN_PASSWORD='replace-with-a-long-unique-password'
php -S localhost:8000
```

Open `http://localhost:8000`. The first review/question submission creates `data/submissions.sqlite`. Open `/admin.html` to sign in and approve or delete pending submissions. Approved submissions appear on the Reviews & Questions page. Use HTTPS in production. Keep the `data/` directory writable by PHP but not publicly downloadable; the included `.htaccess` denies direct access on Apache. Set a strong password in the hosting environment, never in JavaScript or HTML. Back up the SQLite database regularly.

If your host does not support PHP + PDO_SQLite, connect the form endpoints to a secure hosted backend before launch. Do not simulate administrator authentication in browser-side JavaScript.

## Deployment

1. Upload the entire project folder contents to the website document root of a PHP-enabled host.
2. Set the `ADMIN_PASSWORD` environment variable in the hosting control panel.
3. Enable HTTPS and confirm PHP extensions `pdo_sqlite` and `mbstring` are available.
4. Ensure PHP can write to `data/`; ensure the database folder is blocked from direct web access.
5. Test a sample review/question, sign in at `/admin.html`, approve it, confirm public display, then delete a test item.
6. Connect the domain and verify the YouTube and WhatsApp destinations.

## Functional notes and boundaries

- Five independent HTML pages with shared header/footer, active navigation state and mobile menu.
- WhatsApp CTAs open `wa.me/919113223168` with relevant pre-filled text.
- Contact enquiry validates required name/course and opens a WhatsApp message for user confirmation.
- The supplied MP4 is embedded on the home page as a featured video. The YouTube subscribe button links to the supplied channel. A live latest-video embed was not fabricated because a specific video URL/ID was not supplied.
- Reviews and questions are private/pending until an administrator approves them. Admin can approve or delete. No negative review is automatically hidden based on sentiment; moderation is for spam, abuse, privacy and relevance, not suppressing legitimate criticism.
- This is an informational counselling website. It does not promise admission, fee reductions or outcomes. Course eligibility, fees and availability remain subject to applicable institutions and counselling rules.

## Budget plan (development cap: ₹10,000)

| Work item | Allocation |
|---|---:|
| Requirements review and information architecture | ₹1,000 |
| UI design and responsive HTML/CSS | ₹3,000 |
| JavaScript interactions and enquiry forms | ₹1,500 |
| PHP + SQLite moderation backend | ₹2,000 |
| QA, accessibility, SEO basics and deployment handover | ₹1,500 |
| Contingency | ₹1,000 |
| **Total** | **₹10,000** |

Domain, hosting, email service and any recurring third-party fees are excluded, as requested. This is a budget allocation, not a vendor invoice or quote.

## Verification summary

- Source-level checks: all five required page files exist; local navigation and asset references are present; JavaScript syntax and PHP syntax were checked where the relevant runtimes are available.
- Manual browser/device testing and production-host testing have not been performed in this environment. Before launch, verify the site on current Chrome, Firefox, Safari and Edge, plus Android/iOS viewport sizes; test WhatsApp handoff, video playback, PHP submission, admin login, approve/delete, HTTPS and database permissions.
- No real visitor review/question is preloaded. No unsupported founder biographies, phone numbers or organizational claims have been added beyond the supplied guide.


## Recent visual and content refinements
- YouTube calls to action link to the official College Anna Guide channel: https://youtube.com/@collegeannaguide?si=UWPQSXdYWuWmushX
- Added locally stored campus, medical education, engineering and counselling images in WebP format.
- Added clearly labelled illustrative demo reviews; these are not real or verified testimonials. Replace them with genuine approved feedback before public launch.
- Refined responsive card grids, image sizing, navigation spacing, forms and content alignment.
