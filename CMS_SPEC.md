# JKS website + BOH admin portal — build spec

## Goal
`site/index.html` is the finished, approved public website for JKS Smart Technical Services (static HTML, CSS and JS, with photos in `site/media/`). Turn it into a database-driven site with a staff-only **back-of-house (BOH) admin portal** at `/admin`. Staff can create, read, update and delete every piece of content the public site shows, without touching code.

**The public site must look and behave exactly like `site/index.html`**: the same markup structure, class names, CSS, fonts, scroll animations, the motion-sensor spotlight hero, the text-roll navigation, the WhatsApp booking form and the reduced-motion handling. Only the *content* moves into the database. Keep every `<style>` and `<script>` block verbatim, and render the content into the same HTML the page has today.

## Stack
- Node + Express + TypeScript, PostgreSQL (Replit DB), React + Vite for the admin UI only.
- The public site is **server-rendered** HTML (template functions that output the current markup from DB content), so it stays fast and SEO-friendly. No React on the public page.
- Image uploads go to Replit Object Storage. Use `sharp` to resize to a maximum of 2000 px, convert to WebP plus a JPEG fallback, and strip EXIF data.
- Seed the database from the current content of `site/index.html` and copy `site/media/*` into storage, so the first deploy looks identical to the static page.

## Content model (all editable in the admin)
**Site settings** (single record): company name, tagline, logo, favicon, SEO title, meta description, social share image, WhatsApp number, default booking message, location text, footer copyright, design credit (keep "Design: 8B", which the MIT license notice requires).

**Contacts** (list, sortable): name, role/label, phone, show on site (yes/no).

**Emails** (list): label, address.

**Social links** (list, sortable): platform (Facebook, Instagram, TikTok, LinkedIn, X, YouTube, other), URL, visible. The footer "Follow" column renders these as real links (`target=_blank rel=noopener`). The current site has only plain labels because the URLs are still missing.

**Navigation**: desktop links and the full-screen phone menu items (label, target section), sortable, plus the nav CTA label and link.

**Sections** (ordered list): every section has `type`, `enabled` (show/hide), `sort order`, `heading` (the two lines of the big title), `intro`. Staff can reorder sections, hide or show them, and duplicate a section where its type allows it. Section types and their items:

| Section (id in page) | Fields | Repeating items (full CRUD + drag reorder) |
|---|---|---|
| Hero `#opening` | kicker, title line 1, title line 2, subtitle, primary CTA label + link, secondary link label + target, back-wall image, hint text (desktop), hint text (touch) | — |
| Service lines `#squads` | heading, intro | service line: name, photo, photo alt text, audience line, description, tags (list). Its count label ("8 services") is computed from the services linked to the line. |
| Recent work `#week` | heading, intro | work item: big outline word (max 5 characters), category label, title, text, photo, alt text |
| Why JKS `#promises` | heading, intro | promise: line, text. **Exactly 4 items**: the scroll animation is built for 4 rows, so the admin enforces this. |
| Full list `#fixtures` | heading, intro | service: name, service line (relation), short description, WhatsApp message (default: "Hello JKS, I would like a free inspection for: {name}") |
| On site `#coaches` | heading, intro | row: first word, second word, photo, alt text, role line, caption |
| How it works `#join` | heading, intro | step: title, text (numbered automatically) |
| Who we work for `#fees` | heading, intro, bottom line text, bottom button label + link | column (max 3): small label, big word, bullet list |
| FAQ `#faq` | heading | question, answer |
| Contact `#contact` | three big rolling lines, form title, button label, success text | the service dropdown is built automatically from the full list |
| Footer | footer columns (heading + links), big footer word | — |

Rules: `--len` CSS variables that the page computes from text length (promise lines, contact rows, footer word) must be recalculated from the stored text when rendering. Image fields need alt text before saving.

## Admin portal (`/admin`)
- **Login**: staff accounts with email and password (bcrypt), secure httpOnly session cookies, CSRF protection, and a rate limit of 5 failed attempts per 15 minutes per IP and email. Password reset by an owner, no email service needed.
- **Roles**: *Owner* can do everything, including managing staff accounts (invite with a temporary password, deactivate, change role) and site settings. *Editor* can edit content and media, but not users or settings. Seed the first owner from Replit Secrets `ADMIN_EMAIL` and `ADMIN_PASSWORD`, and force a password change on first login.
- **Dashboard**: list of sections in page order, with drag handle, show/hide toggle, last edited by and when, and an Edit button. A "View site" link.
- **Section editor**: form for the section's fields plus a table or cards of its items with Add, Edit, Duplicate, Delete (with a confirm step) and drag reorder. Show a live preview pane that renders the public section in an iframe as the staff member edits (unsaved changes are previewed through a preview endpoint).
- **Media library**: upload (drag and drop, jpg/png/webp up to 10 MB), grid with search, alt text, where-used list, replace (keeps every place that uses it), and delete (blocked while the image is in use).
- **Settings, Contacts, Social links, Navigation** pages as above.
- **History**: every save stores a revision (who, when, before/after JSON). Per section, staff can view the last 30 revisions and restore one. There's also an activity log page for owners.
- **Validation**: URLs must be http(s), `tel:`, `mailto:` or `#section`. Phone numbers are in UAE format. Required fields are marked.
- The admin UI is clean and mobile-friendly, in JKS brand colours: teal `#1894B6`, ink `#0B0E12`, light `#F3F7F8`.

## Public API
- `GET /api/content` returns the full published content as JSON (cached for 60 s and cleared on save).
- The public page is re-rendered from the DB on request, with in-memory caching that is cleared on any save.

## Done when
1. `/` looks identical to `site/index.html` after seeding (compare at 390 px and 1440 px).
2. An editor can change any text, swap any image, add a FAQ, hide a section, reorder sections, and add a real Instagram link, and each change shows on `/` straight after saving.
3. Non-logged-in users get a 401 on every `/admin` API route.
4. Lighthouse accessibility on `/` is 95 or higher, and there are no console errors.
