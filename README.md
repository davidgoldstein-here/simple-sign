# Simple Sign

Upload a PDF contract, fill it in, sign it, and download the finished PDF.

**Try it:** https://simple-sign-pdf.netlify.app

Your contract is never uploaded. It is read, filled in and saved in your own browser.

## What it does

- Finds the blanks in a contract: signatures, initials, dates, text blanks and checkboxes
- Asks which signer you are, and shows only that person's spots
- Fills repeated details (like your name) everywhere from one entry, and sets dates to today
- Lets you draw or type your signature and initials, in English or Hebrew
- Puts initials on every page at once, or one page at a time
- Lets you add a spot it missed, move one, or remove one

## Good to know

- Made for computers, not phones.
- Works best on typed PDFs with underlined blanks (`_____`). Scanned contracts and blanks drawn as lines aren't detected, but you can add those spots by hand.
- It finds blanks by their English labels ("Signature", "Date", "Initials"). You can type your details in Hebrew, but blanks in a Hebrew contract may not be recognized.
- This places a signature on a PDF. It is not a certified e-signature and has no audit trail.

## Run your own copy

The whole site is one file: `site/index.html`. Open it in a browser, or put the `site` folder on any web host. There is nothing to install or build.

You need an internet connection, because the page loads its PDF tools and fonts from the web.

Built with [PDF.js](https://mozilla.github.io/pdf.js/) and [pdf-lib](https://pdf-lib.js.org/).

## License

[MIT](LICENSE): free to use, change and share.
