# Microblading by Sharmi: sample site

A one-page sample website for **Microblading by Sharmi**, Sharmi's eyebrow microblading business in Columbus, Ohio (43220). Phone and text: (614) 581-6391.

Live URL: https://microblading-by-sharmi.apps.airoxlab.com/

## What's here

- `index.html`: the whole site in one file (inline CSS and JS, Google Fonts Cinzel, Parisienne and Rethink Sans). Mobile-first and dark-mode aware, with a sticky Call/Text bar on phones. Sections: hero with a before/after, at-a-glance strip, before & after gallery (8 clients, 4 shown, "Show 4 more"), the four Facebook reviews, about Sharmi, booking steps with an appointment-request form, contact.
- The appointment form opens the visitor's texting app with a message to (614) 581-6391 (name, phone, service, first time or touch-up, preferred days/times, notes). If the texting app doesn't open, it shows the message to copy, plus an email option.
- `img/`: WebP before/after crops, Sharmi's photo, and `og.jpg` (1200x630 share image).
- Sendra tracking: the tracker script, `data-section` / `data-track` names, and a `Quote request sent · <service>` event on the form.

## Sources

Everything comes from the business's own Facebook page, https://www.facebook.com/sharmi7771, and its Google Maps listing.

- Sharmi's description of herself (esthetician, professional resin artist, certified microblader), phone, email and town: the page's Intro and About sections.
- Photos: client before/after photos Sharmi posted on the page (2018–2021), cropped to the brows; clients are not named. Sharmi's photo is the page's profile picture. No stock photos.
- Reviews: all four Facebook recommendations, word for word, first name and last initial.
- Prices, hours and a street address are not public, so none are shown. The design's lotus comes from Sharmi's own logo.

## Deploy

Static files only. Upload the folder to any static host with `index.html` at the root. No build step. Canonical, Open Graph and JSON-LD already point at the live URL above.
