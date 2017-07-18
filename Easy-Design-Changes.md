index.html has several design variables that are easily changed. Search the program for the line `// set design variables`; it should be around line 80.

* leftAlign determines where the X position of the left nodes, and subsequently the left position of everything. Its minimum value is 450. If you change leftAlign, you may also want to change the css for p's left position. Search for `p {`. Currently left is hand set to leftAlign-250, but you can make it whatever you like. This section determines where the descriptive text at the bottom of the screen appears.
* topAlign determines the position of the first text element on the left and right.
* betweenSpaceX determines how much space there is between the left nodes and the right nodes. Set this to a minimum of 300.
* betweenSpaceY determines how much space there is between text elements on the left and right.
* nodeSize determines the radius of each node.
* highlightColorLeftClick determines the highlight color for clicks on the left side. (highlightColorLeftClick and highlightColorRightClick are currently set to the same colors.)
* highlightColorRightClick determines the highlight color for clicks on the right side. (highlightColorLeftClick and highlightColorRightClick are currently set to the same colors.)
* highlightColorLeftHover determines the highlight color for hovering on the left side. (highlightColorLeftHover and highlightColorRightHover are currently set to the same colors.)
* highlightColorRightHover determines the highlight color for hovering on the right side. (highlightColorLeftHover and highlightColorRightHover are currently set to the same colors.)
* h