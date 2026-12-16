# Queen of December — a birthday galaxy for Leen

An animated birthday surprise website: a sealed gift opens into a
particle tunnel, then a rotating 3D galaxy with a particle birthday
cake, a crown of stars, orbiting birthday phrases in English and
Arabic, and tappable golden stars with dedication cards. A password
lock protects a photo album, followed by a typewriter birthday letter
and a make-a-wish candle finale with fireworks.

## Privacy

The album photos are **not** stored in plain form anywhere in this
repository. Each photo is encrypted with AES-256-GCM; the key is
derived in the visitor's browser from the password they type
(PBKDF2-SHA256, 310,000 iterations). Decryption happens entirely
client-side via WebCrypto — without the correct password, the album
cannot be viewed or extracted from the published files.

## Run it

Open `index.html` from the published GitHub Pages link (recommended,
so the encrypted album can load and decrypt), or serve the folder with
any static server. Music starts when the gift is tapped.

Built with Three.js (bundled locally in `vendor/`), no build step.
