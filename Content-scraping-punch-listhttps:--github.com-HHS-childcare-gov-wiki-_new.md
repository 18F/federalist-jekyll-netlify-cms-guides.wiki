# Tweaks to scraping prior to the final content pull

1. State Resource pages
    * Editing `scripts/scrape-state-pages.js`
    * Free text notes underneath links on state resource pages should be brought in
    * Store the value in a fourth property on the object called `note` (other props: `href`, `type`, `descriptor`)
2. Consumer Education pages
    * Editing `scripts/scrape-consumer-ed.js` 
    * Section header pages are missing the "nav" area at the bottom of the page?
    * Apply kramdown IAL/style on Consumer Education pages so that text wraps correctly
        * We may need to pay attention during scraping whether the current image is allowing text to flow to the left or to the right and dynamically apply style based on that

