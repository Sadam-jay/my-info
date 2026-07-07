# Found Me? — Lost & Found QR Tag

A single-page, mobile-first contact card for a lost-item QR tag. Stick the tag
on a bag, bike key, phone, laptop, or bike; whoever finds it scans a
2cm × 2cm QR code and lands here to reach the owner instantly — call, email,
or Instagram DM, no forms, no tracking.

## Files

- `index.html` — the entire site (HTML/CSS/JS, no build step, no dependencies besides Google Fonts).

## Editing your details

Open `index.html` and search for `EDIT`. There's a summary block near the top
of `<head>` listing every field, and each matching spot in the page body is
marked with an `<!-- EDIT: ... -->` comment:

- Owner name
- Phone 1 (primary) — update both the `tel:` link and the visible number
- Phone 2 (backup) — same
- Email — update the `mailto:` link and visible address
- Instagram — update the profile link and `@handle`

## Hosting

The QR code encodes a URL, not the file itself, so the page needs to be
hosted somewhere reachable. Free options:

- **GitHub Pages** — push this repo, enable Pages on the `main` branch.
- **Cloudflare Pages** — connect the repo or drag-and-drop `index.html`.

Keep the resulting URL as short as possible (a custom domain or a shortened
link) — the shorter the URL, the larger and more scannable the QR modules
will be at 2cm.

## Generating the QR code

Use error correction level **H** (highest) when generating the QR — it keeps
the code scannable even if the plastic tag gets scratched. Point it at your
hosted URL.

## Local preview

No build step required — just open `index.html` in a browser, or for a
closer mobile approximation use your browser's device toolbar / responsive
mode.
