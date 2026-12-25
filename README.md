# Ariel Chang — Engineering & Design portfolio

A responsive static website that needs no build step or third-party services. It includes a work gallery, four project details, a profile, and a print-friendly résumé. The air engine PDF is the original supplied file; the boat PDF is a web-optimized copy of the supplied drawing.

## Local preview

Open index.html directly in a browser, or run `python3 -m http.server 8000` from this directory and visit http://localhost:8000.

## GitHub Pages

1. Create a public repository named **arielxchang.github.io** in the arielxchang account.
2. Upload all contents of this directory (including assets/ and .nojekyll) to the main branch.
3. In Settings → Pages, select Deploy from a branch, main, and / (root).
4. Open https://arielxchang.github.io once Pages finishes publishing.

Review the résumé text, contact email, project descriptions, and the original coursework drawings (which include team names) before publishing. No employer drawings are included. The résumé web version intentionally omits the phone number. Replace it with a reviewed public PDF if desired.

For more projects, add a gallery card, a corresponding data-view section, and the title entry in the routing script. All styles are in index.html; original image and drawing files live in assets/.
