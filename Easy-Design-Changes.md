connectingLines

***

index.html has several design variables that are easily changed. Search the program for the line `// set design variables`; it should be around line 80.

*leftAlign* determines where the X position of the left nodes, and subsequently the left position of everything. Its minimum value is 450. If you change leftAlign, you may also want to change the css for p's left position. Search for `p {`. Currently left is hand set to leftAlign-250, but you can make it whatever you like. This section determines where the descriptive text at the bottom of the screen appears.

*topAlign* determines the position of the first text element on the left and right.

*betweenSpaceX* determines how much space there is between the left nodes and the right nodes. Set this to a minimum of 300.

*betweenSpaceY* determines how much space there is between text elements on the left and right.

*nodeSize* determines the radius of each node.

*highlightColorLeftClick* determines the highlight color for clicks on the left side. HighlightColorLeftClick and highlightColorRightClick* are currently set to the same color.

*highlightColorRightClick* determines the highlight color for clicks on the right side. HighlightColorLeftClick and highlightColorRightClick* are currently set to the same color.

*highlightColorLeftHover* determines the highlight color for hovering on the left side. HighlightColorLeftHover and highlightColorRightHover* are currently set to the same color.

*highlightColorRightHover* determines the highlight color for hovering on the right side. HighlightColorLeftHover and highlightColorRightHover are currently set to the same color.

*regColor* determines the non-highlighted color for text and the outline of the nodes.

*regLineColor* determines the non-highlighted color for lines.

*regNodeColor* determines the non-highlighted color for nodes.

*regLineWidth* determines the non-highlighted width of the lines.

*regNodeWidth* determines the non-highlighted width of the nodes.

*thickLineWidth* determines the highlighted width of the lines.

*thickNodeWidth* determines the highlighted width of the nodes.

*font* is set to the name of the Google Font. To change font, also change the line in the HTML at the beginning: `<link href="https://fonts.googleapis.com/css?family=`[font variable name]. link:https://fonts.google.com/[Google Fonts] will help you there.

*fontSize* determines the size of everything except the heading at the top.

*fontSizeTitle* determines the size of the heading at the top.

*minDate* determines the earliest publication date to include in the dataset and in the timeline at the bottom.

*maxDate* determines the latest publication date to include in the dataset and in the timeline at the bottom.

*sortLeft* sets the default sorting on the left side (either alphabetize or date)

*sortRight* sets the default sorting on the right side (either alphabetize or date)


bubbleChart

***

*scheme* determines what color scheme to use. See the link:https://github.com/d3/d3-scale/blob/master/README.md#schemeCategory10/[documentation] to choose a color scheme.