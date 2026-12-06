# Design snapshot: design-v1 (December 2026)

This branch keeps the look of the site as of 5 Dec 2026 (commit `ab4b6de`,
"Add Blackjack"): the "Things I've designed and built." portfolio page with the
Inter font and a grid of project cards.

- `design-v1-original` (branch): the exact original, never changes.
- `design-v1` (this branch): the same design, kept up to date with any new
  tools or games added to the live site later.

## Keeping new tools and games in this design

When a new tool or game card is added to `main`, add the same card here too:
copy one `<a class="card">` block in `index.html`, change the link, title,
description and image, and copy its image into `images/`. Don't change any
other styling on this branch.

## Reverting the live site to this design

The live site (GitHub Pages) serves the `main` branch. To switch back:

    git checkout main
    git checkout design-v1 -- index.html images
    git commit -m "Revert to design-v1"
    git push origin main

(Or ask Claude: "revert the site to design-v1".)

## Behind-the-scenes extras kept in this design (6 Dec 2026)

`index.html` here also carries the non-visual improvements from `main`: it wakes
the game servers when the page opens, has the search title, description and game
tags, links the icon files, and tells screen readers that games open in a new
tab. The icon files, `robots.txt`, `sitemap.xml` and `404.html` live on `main`
and stay there when you revert. The look of the page is unchanged.
