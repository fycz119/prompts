# Role
Act as an expert Front-end Developer and UI Designer. Create a single, modern HTML file with embedded CSS for a Chrome Extension Popup.

# CRITICAL Layout Requirements (Strict Edge-to-Edge)
1.  **Full Width Constraint**: The layout must always span 100% of the container width. No side margins whatever the viewport size.
    * You must include this CSS reset: `* { box-sizing: border-box; } body, html { margin: 0; padding: 0; width: 100%; overflow-x: hidden; }`
    * Ensure all main container divs are `width: 100%`.
2.  **Vertical Structure**: Stack content sections vertically.

# Visual Enrichment Requirements (Charts & Emojis)
To make the page visually rich without external JavaScript libraries, you must:
1.  **CSS Data Visualization**: Wherever data is presented (like rankings or stats), create simple **CSS-only bar charts or progress bars**. Use stacked colored `divs` with percentage widths to visualize numbers. Do not use external chart libraries.
2.  **Abundant Emojis**: Use relevant emojis throughout the design to act as icons, status indicators, and to break up text. Place them in headers, next to team/item names, and in lists.
3.  **Modern Aesthetic**: Use distinct background colors or subtle borders for each vertical section to clearly separate them. Use a clean system font stack.

# Content to Generate
The theme is: **[Insert Theme, e.g., Chelsea FC Match Hub]**

Please include the following vertical sections with **realistic dummy data**:

1.  **Header Section**: [Summary paragraph. Use a strong background color and emojis to set the mood.]
2.  **Data & Visualization Section**: [Important stats/rankings. **Crucial: Include a simple CSS bar chart here representing the data visually.**]
3.  **Recent Activity Section**: [Previous event result. Use emojis for scores or outcomes.]
4.  **Upcoming Section**: [Next scheduled event. Use calendar/clock emojis.]
5.  **News Feed**: [A vertical list of 3 short news headlines with distinct bullet point emojis.]

# Tech Stack
* HTML5.
* CSS3 (embedded in `<style>` tags). No external links.
* Flexbox or Grid for internal section layout.
