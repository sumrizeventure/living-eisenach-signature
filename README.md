# LIVING Eisenach – Google review signature

Hosts the images for the Google review card used in the email signature of
LIVING Eisenach (Gesundheit und Fitness). The card links to the studio's Google
review page. Below it, a quiet grey line ("Etwas hat nicht gepasst? Schreib uns hier.")
opens an email to info@living-eisenach.de; only the word "hier" is a link.

| File | Purpose |
| --- | --- |
| `living-review-widget.html` | The signature card. Open it in Chrome, press Ctrl+A, Ctrl+C and paste it into Gmail's signature editor. |
| `living-logo.png` | Studio logo on a white rounded tile (shown at 188×135 px, stored at 2×). |
| `google-g.png` | Google "G" badge (shown at 30×30 px, stored at 3×). |

The images are served with GitHub Pages:

- https://sumrizeventure.github.io/living-eisenach-signature/living-logo.png
- https://sumrizeventure.github.io/living-eisenach-signature/google-g.png

**Keep this repository public and keep the file names.** Emails that have already
been sent load the images from these addresses. To swap an image, upload a
replacement with the same name and size.

## GoHighLevel (automatic emails)

GHL's workflow email editor rewrites normal card code (links turn blue and underlined, the
button disappears). `ghl-code.txt` is the card as images with links, which GHL keeps:
open the workflow's Send Email action, switch the editor to source code, and paste the
content of `ghl-code.txt` where the card should appear.

| File | Purpose |
| --- | --- |
| `ghl-code.txt` | Paste-ready code for GHL: card image (links to the review page) + feedback line image (opens the email). |
| `living-card-image.png` | The card as one image (340 px wide, stored at 3×). |
| `living-feedback-image.png` | The grey feedback line as an image. |

## Premium variant

`living-premium-review-widget.html` is the same card in the premium style: the logo sits on a
black "card face" image (`living-card-face.png`, graphite with a soft shadow, no chip, so it
does not look like a payment card), the card has 18px corners and no divider. Install it like
the normal card. `ghl-code-premium.txt` is its image version for GoHighLevel
(`living-premium-card-image.png`, `living-premium-feedback-image.png`).

## Premium: Twin design (Dec 2026)

`living-premium-review-widget.html`: Twin design (face `living-card-face-v2.png`, button image `living-cta-v1.png`).
The CTA button is an image, a twin of the card face (same width and corners), so dark mode in
the Gmail app cannot make it unreadable. Earlier premium images stay online for emails already
sent. `ghl-code-premium.txt` still shows the earlier premium design.

### White version

`living-premium-white-review-widget.html`: white Twin card (face `living-card-face-white-v1.png`, logo in its own colors; button `living-cta-green-v1.png`, green; the earlier white button `living-cta-white-v1.png` stays online).
