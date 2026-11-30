# present-time composition (PTC) website

Static website published with GitHub Pages from the `docs/` folder,
at https://present-time-composition.eu (domain and email at all-inkl, KAS account w0145429).

- Pages: `docs/*/index.html`
- Design: `docs/assets/style.css`
- Menu: `docs/assets/menu.js`, contact form: `docs/assets/contact.js`

## Maintenance notes

- After changing `docs/assets/style.css` or any `docs/assets/*.js`, raise the
  `?v=...` number in the page links so browsers fetch the new files.
- Page descriptions, share images and icons: `perl tools/meta.pl`
  (descriptions are listed at the top of that file).

## Deep-dive page (unpublished for now)

The deep-dive page is taken off the site while its contents are reviewed. It is kept
on this computer in `unpublished/deep-dive/` (index.html, four PDFs in `files/`, and its
banner, video still and share image in `images/`), which is not uploaded to GitHub.
Ilana Reynolds' lab notes (`ptc-music-dance-lab-notes-2017.pdf`) are also hidden from the
PTC_Dance page; the page code marks where their Texts section was. The Cincinnati recording
it plays is at `docs/audio/` (shared with the Cincinnati page). To publish it again:

1. Move `unpublished/deep-dive/index.html` to `docs/deep-dive/index.html`, the PDFs to
   `docs/deep-dive/files/`, and `images/deep-dive.jpg`, `images/video-weimar-2011.jpg` and
   `images/share/deep-dive.jpg` to the same paths under `docs/images/`.
2. Put the `deep-dive` link back into the about menu on every page (after "testimonials").
3. Remove the `#` in front of the deep-dive line in `tools/meta.pl` and run it.
4. If the YouTube video comes back, put the YouTube parts of the privacy policy back
   (kept in `unpublished/privacy-youtube.html`, with instructions).
5. Set the page's `?v=` numbers to the current ones used on the other pages.

## PTC @ Belvedere (unpublished for now)

Taken off the site until the participants' photo permissions are cleared. Everything is kept
on this computer in `unpublished/belvedere/`, in the same folders as on the site:
the project page (`past/ptc-at-belvedere/index.html`), the 15 album photos with thumbnails
(`images/albums/belvedere-*.jpg`), the card photo (`images/project-belvedere.jpg`) and the share
image (`images/share/belvedere.jpg`). `docs/past/ptc-at-belvedere/` currently only forwards to the
Past page. To publish it again:

1. Copy the files from `unpublished/belvedere/` back into `docs/` (same paths; the project page
   replaces the forwarding page).
2. Put the card back on the Past page, after Cincinnati:
   `<article class="project"><a href="ptc-at-belvedere/"><div class="project-photo"><img class="photo" src="../images/project-belvedere.jpg" alt="Young musicians with strings and accordion listening in a circle"></div><h2>PTC @ Belvedere</h2></a></article>`
3. Add "Andreas Welskop" back to the Past page's photo credit, and "PTC @ Belvedere" to the Past
   description in `tools/meta.pl`; remove the `#` in front of the Belvedere line there and run it.

## PTC_Music workshop clips (unpublished for now)

The 58 YouTube clips from the April 2017 workshop were taken off the PTC_Music page
(`docs/past/ptc-music/`, formerly "PTC Music Advanced Lab" at `/past/ptc-music-advanced-lab/`, which now forwards there) while the team decides which
to publish. The whole section is kept in `unpublished/ptc-music/workshop-clips.html`; to bring
clips back, paste the section (or a shortened list) in place of the comment after the Video section.

## Impressum and Datenschutz

- **Impressum:** every "Impressum" link goes to OMA's page, https://othermusicacademy.eu/kontakt/.
  `docs/impressum/` only forwards there. Our own Impressum draft is kept locally in
  `unpublished/impressum/`; to use it again, move it back into `docs/`, point the footer links
  back to `impressum/` and remove the `#` in front of its line in `tools/meta.pl`.
- **Datenschutz:** our own page, `docs/datenschutz/` (German, legally binding), based on
  Datenschutz-Generator.de and marked "Vom Websiteinhaber angepasst" above their link, as their
  FAQ requires. The English translation is `docs/privacy/`; when one changes, change the other.
  Footer "Datenschutz" links go to the German page; the English-language links (contact form,
  video notes) go to `privacy/`.

## Domain setup (present-time-composition.eu)

- `docs/CNAME` tells GitHub Pages the site's address; `$BASE` in `tools/meta.pl` is used
  for the share links.
- DNS in KAS → Tools → DNS-Einstellungen: four A records for the domain itself
  (185.199.108.153, .109.153, .110.153, .111.153) and `www` as a CNAME to
  `present-time-composition.github.io`. The MX and SPF (TXT) records stay at all-inkl,
  so email keeps working.
- "Enforce HTTPS" is ticked in GitHub → Settings → Pages.
