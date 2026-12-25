# TASK-002 Implementation Plan

## Approach
1. `assets/screens/`: six drawings in one style, from the layouts the apps have.
2. One shape for the six pages, in the front page's own type, colours and components.
3. `index.html`: the cards take the place of the two panels under the same `#apps`, so old links still land there.
4. `styles.css`: what is hidden until it scrolls into view is hidden only where scripts run. It was hidden without
   them too, although the README has always said the page works with JavaScript off.
5. The social card is redrawn in the wiki repository, where its source is, and copied here.

## Facts
Every claim on the six pages is in the wiki or the app's README. Where they and this site could drift, the page links
to the wiki rather than repeating it.

## Risks & Rollback
- Risk: file names change in a release. The README lists the five places that name them.
- Rollback: revert the merge commit.
