## Overview 

The **Skip to Landmarks and Headings** extends the [Chrome/Firefox] browser to efficiently identify and navigate to ARIA landmark regions and HTML section headings of a web page.  The extension provides a menu of landmark regions and an outline of the heading structure of the page.  The menu can be open using a shortcut key (ALT+2) and the menu of landmarks and headings can be navigated using the cursor keys.  Activating a menu item scrolls the item into view and moves keyboard focus to that section of the page.  This provides a means for people using the keyboard to efficiently navigate to specific content on the page.  


### Keyboard Navigation and WCAG ByPass Blocks

The extension implements a long standing browser accessibility requirement to implement keyboard navigation to landmark regions and section headings based on the W3C [WCAG Success Criteria 2.4.1 Bypass Blocks](https://www.w3.org/TR/WCAG/#bypass-blocks) requirement and the W3C [UAAG Requirement 9.9 Structured Navigation](https://www.w3.org/TR/UAAG/guidelines.html#tech-nav-structure).    

### Page Outline
The menu of section headings also provides an outline of the web page allowing all users to identify the types of content of a web page without having to scroll through the document. 

### ARIA Landmarks  

[ARIA landmarks](https://w3c.github.io/aria-practices/#aria_landmark) are a powerful way to make web pages more accessible by identifying the layout and organization of a page to users of assistive technologies.  Many HTML elements like main, nav, aside, header and footer define landmarks automatically.  The extension helps developers see the The use of HTML headings (h1-h6)  
