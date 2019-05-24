## Algorithm for getAvailableHeadings function

Determining which heading levels are available at any point within the document

### Overview

The original algorithm was based on finding the heading that precedes the current insertion point (CIP), if such heading exists. The variable used for storing the tag name of that heading was named `lastHeading`, and its value is `null` when there are no previous headings.

The new algorithm is based on the recognition that looking ahead from the CIP to the next heading, if it exists, could prevent enabling the insertion of headings with levels that would create an out-of-sequence (OOS) situation.

#### Old algorithm
For example, if the CIP is between an `h3` and an `h4`, the old algorithm, which took into account only the previous heading, would have allowed headings ranging from the top-most level in the configuration (based on `startIndex` -- see below), which, for this example, let us assume is an `h2`, down to the heading that is one level below the previous heading.

Thus, the available headings list (AHL) would be `['h2', 'h3', 'h4']`. However, if an `h2` heading is inserted between the `h3` and `h4`, this creates an OOS situation, due to the gap between the `h2` and the `h4`.

#### New algorithm
Continuing with the example described above, by determining that the next heading is an `h4`, the new algorithm excludes headings above the level of the previous heading. The AHL it returns is `['h3', 'h4']` and the OOS situation is avoided.

### vars `startIndex` and `endIndex`

### vars `indexPrev` and `indexNext`
