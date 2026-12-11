# Fieldmark Studio

A fictional starting point for the portfolio and creative studios design family. Everything about Fieldmark Studio is made up: replace it all before you publish.

<p align="center"><strong><a href="https://sebharmsworth.github.io/unremarkable-06-portfolio-and-creative-studios/">View the live demo</a></strong> · <a href="https://github.com/SebHarmsworth/unremarkable-06-portfolio-and-creative-studios/generate">Use this template</a></p>

<p align="center">
  <img src="docs/screenshots/desktop.png" alt="Fieldmark Studio home page on a laptop" width="72%">
  <img src="docs/screenshots/phone.png" alt="Fieldmark Studio home page on a phone" width="22%">
</p>

> **Illustration and design rooted in place.** A ready-made website for small UK businesses, built on the Unremarkable design system and edited in your browser with Unremarkable CMS. No code needed.

## Look and feel

<img src="docs/screenshots/palette.svg" alt="Colours: brand #292725, accent #694d48, background #f7f6f4" width="100%">

- **Fonts:** DM Serif Display for headings, Inter for text. Both are open-licence fonts served from your own site, so no visitor data goes to a font service.
- **Shape:** square corners and airy spacing.
- **Change it any time:** in **Site settings → Theme** you pick the colours, corners and fonts. The editor warns you before text becomes hard to read.

## What you get

- **Accessible:** 0 accessibility errors on every page (axe, WCAG 2.2 AA), checked on phone and desktop. Keyboard friendly, with clear focus outlines.
- **Fast:** Lighthouse mobile scores of 99 for performance, 100 for accessibility and 100 for best practice (home page, 10 December 2026).
- **Works everywhere:** phones to wide screens, and menus that work without JavaScript.
- **UK essentials:** privacy, cookies and terms pages to fill in, business details in the footer, and a check that stops a half-finished site going live.
- **Yours to run:** edit with Unremarkable CMS, host wherever you like, and keep your site and content in your own GitHub account.

### How it's built

Unremarkable design system (colours, type, spacing and components) → a Bulma 1.0.4 theme → this Astro site. Pages are plain Markdown and YAML in your repository, so every edit is a saved, reversible change.


## Make your own copy

1. On this template's page in GitHub, choose **Use this template → Create a new repository**. Pick your own GitHub account or organisation, and choose public or private to suit the host you'll use.
2. Choose where your site will be hosted. [Choosing where your website is hosted](docs/hosting.md) compares the options; we don't recommend one. Check the provider's current terms yourself.
3. Download Unremarkable CMS using the link you were given when you got it. Run `node start.mjs`, follow the setup in your browser, and connect your GitHub App to your new repository only. Each save in the editor is a commit to GitHub; your host decides when the live site updates.
4. Optional, for developers: with Node 22, run `npm ci` and then `npm run build`. The finished site is in `dist`.

## Make it yours

Work through this list in Unremarkable CMS before you publish. Tick each line as you go.

### Your business

- [ ] **Site settings:** replace the business name "Fieldmark Studio", home page title, home page search description and footer text (it says the business is fictional).
- [ ] **Site settings → Contact details:** your real phone, email, address and opening hours. These appear on the contact page and in contact sections.
- [ ] **Site settings → Main action:** the button currently says "View the work" and goes to `/work/`. Change it if you want people to do something else first.
- [ ] **Site settings → Menu:** the menu has Work, Services, Process, About and Contact. Remove any page you don't keep from the menu too.
- [ ] **Site settings → Theme:** the colours, corners and fonts are this family's starting look. Change them if you like; the editor warns you if text would be hard to read.

### This starter's pages

- [ ] **Projects:** "Field notes print series" in **All items** is an example project. Replace it with your own work and fill in the project credits. Show client work only with permission.
- [ ] **Work page:** the photo gallery uses the sample image. Replace it with your own photos and describe each one for people who can't see it.
- [ ] **Services and Process pages:** what you offer, how you work and how to start a project.
- [ ] **Credits:** if your work uses other people's photos, fonts or music, keep a record of the licence.

### Every starter

- [ ] **Placeholders:** the pages have 73 instructions in square brackets: `[fill in: …]`, `[keep one …]` and `[delete …]`. Replace or remove every one. Search each page, and Site settings, for `[` to find them.
- [ ] **Privacy, Terms and Accessibility pages:** complete them for your business. They are templates, not advice; check anything you're unsure of with an adviser.
- [ ] **Sample photo:** `public/images/starter-sample.jpg` (prints and colour studies pinned in a design studio) is generated and fictional. Upload your own photos in **Images**, describe each one, and update `public/images/credits.md`.
- [ ] **Forms:** the contact form is off until you add your form address in **Site settings → Form addresses**. Test it once, then check your privacy notice mentions the provider.
- [ ] **Search engines:** every page except the 404 page starts with **Hide from search engines** switched on, so an unfinished site isn't listed. Switch it off on each page when that page is ready. Leave it on for the thank-you page.
- [ ] **Website address:** once your site is live, open **Configuration** in the editor's sidebar and replace `[fill in: your website address …]` under `website` with your site's address, such as `https://www.example.co.uk`. The editor then shows **View on your website** on each page it can find.
- [ ] **Unused pages:** besides the home, 404 and thank-you pages, this starter has about, accessibility, contact, privacy, process, services, terms, work. Delete any you don't need, and remove their menu and footer links. Keep Privacy, Terms and Accessibility.
- [ ] **This file:** replace this README with a short note about your own site, or delete it.
