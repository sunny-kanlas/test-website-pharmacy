# Sehat Chemists & Pharmacy – test website (Pharmacy)

A small static website for a **fictional** business, used to test the **SEO Strategy** module of Reppoo for the
**Pharmacy** industry. The business, people, phone number and address are made up.

- Live site: https://sunny-kanlas.github.io/test-website-pharmacy/
- Industry template: `Pharmacy_SEO_Strategy_Bible.xlsx`
- Business schema type: `Pharmacy`

## Pages

The pages follow the columns of the "SEO Page Checklist" tab of the industry workbook.

| Page | URL | Checklist column |
|---|---|---|
| Home | `index.html` | Homepage |
| About | `about.html` | About / Our Story |
| Upload prescription | `upload-prescription.html` | Order / Upload Prescription |
| Health products | `health-products.html` | Health Products (OTC) |
| Wellness | `wellness-personal-care.html` | Wellness & Personal Care |
| Services | `services.html` | Services (checks/vaccination) |
| Store & delivery | `store-locator-delivery.html` | Store Locator & Delivery |
| Contact | `contact.html` | Contact |
| Blog | `blog.html` | Blog (template) |

Also on the site: `thank-you.html` (form landing page, `noindex`), `robots.txt`, `sitemap.xml`, `llms.txt`.

## Gaps left on purpose

The site is good but not perfect, so the SEO checks have something to find:

- `wellness-personal-care.html` has no canonical tag.
- The home page FAQPage schema leaves out the last visible question (5 shown, 4 in schema).
- `services.html` links to `lab-tests.html`, which does not exist (404).
- No GA4 / Google Tag Manager code on any page.

## Host it

GitHub Pages, deploy from branch `main`, folder `/ (root)`. Plain HTML and CSS, no build step.
