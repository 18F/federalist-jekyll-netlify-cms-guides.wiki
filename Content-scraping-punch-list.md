# Tweaks to scraping prior to the final content pull

1. Free text notes underneath links on state resource pages should be brought in
    * Editing `scripts/scrape-state-pages`
    * Store the value in a fourth property on the object called `note` (other props: `href`, `type`, `descriptor`)
2. Consumer Education pages are missing the "nav" area at the bottom of the page?
3. Apply kramdown IAL/style on Consumer Education pages so that text wraps correctly
    * We may need to pay attention during scraping whether the current image is allowing text to flow to the left or to the right and dynamically apply style based on that

