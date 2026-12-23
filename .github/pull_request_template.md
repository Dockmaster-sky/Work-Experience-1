<!-- PR title must match the ticket title exactly. See CONTRIBUTING.md. -->

## What changed

<!-- What did you change, and why? Point the reviewer at anything non-obvious. -->

On the phone, the pages are too wide for the screen, and you had to scroll right for part of the content. on review, i found that it was the hero image that was th issue. ( screen shot: CM before hero change).

I adjusted the flex-shrink to '1' in the styles.css folder, for the 'hero-media' element. Then I added a line of code to make the hero-media image be responsive and move to a column-reverse layout at the breakpoint 1260px. (screen shot: cm after change screen width phone) I also set the hero-media width to '100%' at the responsive break 768px.
I then tested to make sure that the image scaled down with the page size properly, and that it switched to a column-reverse layout when the screen size went to 768px, and smaller.

The next bug I addressed was that the Feature cards shrank to a point where they were not readable on smaller screens. I set the playbook-grid element to display: flex; and the flex-direction: column; in the responsive 768px break. (screen shot: CM1 before feature card change, CM1 after feature card change).

The third bug I addressed was that the nav links would overlap at the ipad screen size. I added a responsive break at 880px, and set the 'site-header--home .container' element to flex-wrap: wrap; Then added another break point at 729px and set the 'site-header--home .nav-links' to display: none; which hid the links after they began to overlap for smaller screens like phones. (screen shot: CM2 before links change, CM2 after link change ipad, CM2 after links change, CM2 after link change phone.)

## Before

<!-- Screenshots for visual changes, numbers for performance changes, or the behaviour you saw. -->
I included the screenshots in the open editors tab, under the pull request template.

## After

<!-- The same screenshots or numbers after your change, so the reviewer can compare. -->
I included the screenshots in the open editors tab, under the pull request template.

## How I tested it

<!-- Browsers, screen widths, DevTools measurements, anything you checked by hand. -->
I launched the preview of the website from my VS Code application on localhost:3000 and inspected the site, then dragged my tools further left to see the responsiveness at a variety of screen pixel sizes. Then I set my device toolbar to show the website as an Ipad would see it and scrolled through it again.