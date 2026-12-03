# Shuai Li academic homepage

A static two-page site for GitHub Pages. No build step is needed.

## Files

- `index.html`: Home page (photo, research statement, background, selected awards)
- `research.html`: Research page (working papers and publications, each with a one-sentence summary)
- `style.css`: Shared styles (Georgia Tech navy and gold, Newsreader and Instrument Sans from Google Fonts)
- `assets/shuai-li.jpg`: Portrait, taken from the Google Scholar profile (205 x 256 px). Replace it with a larger photo of the same name for a sharper image on high-resolution screens.
- `assets/favicon.svg`: Browser tab icon
- `assets/Shuai_Li_CV.pdf`: CV linked from the navigation bar and the home page

## Editing

- Text: edit `index.html` and `research.html` directly.
- Papers: in `research.html`, copy one `<li class="paper">` block and edit it. Add `awarded` to its class to show the gold bar used for award-winning papers. A comment at the top of the paper list shows how to add an expandable abstract.
- Colors and fonts: change the variables at the top of `style.css`.

## Publishing on GitHub Pages

1. Push these files to the repository's `main` branch.
2. In **Settings > Pages**, choose **Deploy from a branch**, then branch `main` and folder `/ (root)`.
3. The site appears at `https://<username>.github.io/<repository>/`. To serve it at `https://<username>.github.io/` instead, name the repository `<username>.github.io`.
