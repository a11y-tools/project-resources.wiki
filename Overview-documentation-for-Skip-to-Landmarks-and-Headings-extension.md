## Overview 

"Skip to Landmarks and Headings" extends the [Chrome/Firefox] browser to identify and navigate to ARIA landmark regions and HTML section headings of a web page.  The extension provides a menu of landmark regions and an outline of the heading structure of a page.  The menu can be opened using a shortcut key (ALT+2 or Option+2) and cursors keys can be used to navigate the menu of landmarks and outline of headings.  Activating a menu item scrolls the item into view and moves keyboard focus to that section of the page.  This provides a means for people using the keyboard to efficiently navigate to specific content on the page.  The outline of headings provides an easy way for people to view the topics on a web page without having to scroll through the entire page.    

### Keyboard Navigation and WCAG ByPass Blocks

The Skip to extension implements a long standing browser accessibility requirement to implement keyboard navigation to landmark regions and section headings based on the W3C [WCAG Success Criteria 2.4.1 Bypass Blocks](https://www.w3.org/TR/WCAG/#bypass-blocks) requirement and the W3C [UAAG Requirement 9.9 Structured Navigation](https://www.w3.org/TR/UAAG/guidelines.html#tech-nav-structure).   Many people with disabilities cannot use a mouse or touch pad to navigate the content of a web page and primarily rely on the keyboard for operating the browser.  The built-in keyboard support in browsers is limited to the TAB key to navigate to links and form controls.  The Skip To extension adds additional keyboard support to navigate the landmark and heading structure using the keyboard, a major improvement for accessing the non-interactive content of a page.   

### Heading Outline

The Skip to menu includes an outline of the heading structure of a page for all users view and use for page navigation.  The outline provides a convenient way for users to view the content of a page without having to scroll through the web page. The outline makes the actual section and sub sections of the page visible, which is often difficult to see when just viewing the graphical rendering of a portion of a web page.  

### ARIA Landmarks  

Many people are not familiar with [ARIA landmarks](https://w3c.github.io/aria-practices/#aria_landmark), but they are a powerful way to make web pages more accessible by identifying the layout and organization of a page to users of assistive technologies.  Many HTML elements like main, nav, aside, header and footer define landmarks automatically, so it is important for web designers and developers to understand how to use and create landmark regions.  The Skip To extension provides a convenient way for designers and developers see a list of the landmark regions they have defined.    

### Benefits to Screen Reader Users

Screen readers have built-in functions to separately view the landmark regions and headings of a page, but the Skip to extension also provides benefit to them. By providing a unified and filtered list of the most frequently used regions and top level headings, the screen reader user has a much shorter lists of items to read to get to the most important parts of a web page.  

### Skip To Options

The Skip To extension has an option to configure the number of heading levels used to create the outline.  The benefit of limiting the heading levels is to make the outline shorter and easier to scan for topics of interest.  There is an additional option to limit the list of headings to only headings in the main landmark region.  In well structured pages the main region contains the most important information on the page, limiting headings to the main region makes it easier to identify topics of interest. 


