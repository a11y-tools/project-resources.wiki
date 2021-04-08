## Proposal 1: Designing an Accessible WordPress Theme

### Format
Presentation

### Presenters
* Nicholas Hoyt
* Jon Gunderson
* Robert Slater

### Title (12 Words)
Designing an Accessible WordPress Theme

### Summary (150 words)

WordPress is a popular Content Management System (CMS) for creating websites at the University of Illinois. This session will describe our experience in creating an accessible WordPress theme for the Accessible IT Group website.  The session will discuss the use of headings and landmarks, the creation of an accessible banner menu, adding SkipTo.js for supporting keyboard navigation, keyboard focus styling and adding in third party plugins for managing tables and a calendar.  The banner menu code, which uses an ARIA disclosure menu pattern, and SkipTo.js has been shared for use with the campus template.  The Accessible IT Group website uses the campus CPanel web hosting service.  The theme is available on GitHub for people to use or modify for their own WordPress websites.  We are interested in getting feedback on the design, especially the banner menu for website navigation and SkipTo.js for keyboard support.  Robert Slater will describe how accessibility features are being integrated in the campus WordPress template.

### Details (500 words)

The DRES chose WordPress to host a website for information related to the activities and resources of the DRES Accessible IT Group.  The default themes available for WordPress had accessibility issues, so we decided to build our own theme in order to meet our accessibility requirements.   This provided a more control over html code for pages and posts.  

#### CSS and Color Contrast
* SASS is used to modularize styling of block of content on the website and to build our own style.css file for WordPress.
* We use media queries to adjust styling to common screen widths.
* Colors for text content were tested to meet the WCAG 2.0 WCAG Level AA and AAA requirements.

#### Landmarks and Headings
* There are 5 top level landmarks on the main pages:
  * Banner
  * Search
  * Navigation: Site Menu
  * Main
  * Contentinfo
* On the Post pages have 3 additional landmarks for post navigation:
  * Complementary
  * Navigation: Latest Posts
  * Navigation: Categories
* H1 heading is used to title the page
* H2 headings are used for subsections
* H3 headings are used for subsections and calendar items on the calendar page
* Headings are also for providing accessible names for tables

#### Keyboard Support Support and Focus Styling
* Link and form control focus styling creates a 2px border the current link with focus.
* The link focus styling is in the CSS, so it is consistent between browsers.
* SkipTo.js is used to support bypass blocks requirement of WCAG 2.1 and provides a menu of selected landmarks and headings on the page.

#### Banner Menu
* The banner menu uses an ARIA disclosure menu pattern to implement keyboard navigation.
* The menu is responsive at narrow screen widths to high the top level links and use a "Hamburger" menu to show the top level links.
* SVG images are used to provide an affordance of additional links.

#### Calendar and Table Plug-ins
* A WordPress plugin is used to manage data tables and feedback to the developer results in fixing an accessibility issue with naming and describing table content.
* A WordPress plugin is used to support a calendar function, which mostly accessible, the calendar does have some accessibility issues and we are providing feedback to the owner to try to resolve these issues.

#### Accessibility Checker
* The Accessible IT Group is exploring the use of an accessibility checker from Equalize Digital to help monitor and maintain the accessibility of the website. 

#### Campus Template
* SKipTo.js and banner menu code were contributed to the campus WordPress template.

### Learning Outcomes (50 words)
* Use of landmarks and headings.
* Accessible banner menu design and code.
* Use of SVG images to support high contrast modes of operating systems.
* Using `SkipTo.js` to implement bypass blocks with the Illinois theme feature.

## Proposal 2: Open Source Web Accessibility Evaluation Tools

### Format
Presentation

### Presenters
* Nicholas Hoyt
* Jon Gunderson

### Title (12 Words)
Open Source Web Accessibility Evaluation Tools Developed at Illinois

### Summary (150 words)
Participants will learn how to use free and open source tools developed here at Illinois over the past 16 years to evaluate and understand the accessibility of entire organizations to individual pages based on the requirements of the W3C Web Content Accessibility Guidelines (WCAG) 2.0 Level A and AA requirements.  Participants are encouraged to bring and use their own devices during the presentation to analyze websites and pages of their choice.  The presentation will use the results of participants as a discussion point of how the tools provide information on accessibility and discuss the capabilities and limitations of automated testing tools.   The session will demonstrate manual testing for headings and landmarks using the Accessibility Bookmarklets.  Participants will be encouraged to participate in a monthly open source web accessibility user group meeting to ask questions, provide feedback and help plan the next generation of tools developed here at Illinois.  

### Details (500 words)

#### Functional Accessibility Evaluator 2.1
The Functional Accessibility Evaluator (FAE) 2.1 is designed to evaluate the pages of an entire website.  FAE 2.1 uses a server based browser emulator (e.g. HTMLUnit based utility) to generate the same DOM as a desktop browser and the run the OpenAjax Accessibility Evaluation Library on the DOM after “onload” scripting is completed.  FAE 2.1 provides accessibility information on individual pages and summaries across all the pages.   The summaries provide information on how an individual rule or groups of rules (e.g. WCAG Guideline or Rule Category).  It is designed to allow developers and auditors estimate the accessibility of the pages in an entire website to verify implementation of accessibility features or identify areas of the website that need additional work.  The open source web accessibility 

Functional Accessibility Evaluator 2.0
http://fae.illinois.edu/

#### AInspector WCAG for Firefox

AInspector WCAG is an add-on to the Firefox browser and allows the live DOM of Firefox to be evaluated for accessibility using the OpenAjax Accessibility Evaluation Library.  This is very important in web applications and application frameworks like React that dynamically generate HTML content using Javascript.   A top level sidebar view is a summary of rule results, the number of rules that resulted in a violation, warning, manual check or passed based organized by WCAG Guideline or Rule Category (e.g user preference).   Selecting one of the groups (e.g. a specific WCAG Guideline or Rule Category) in the summary view changes the view to the list of rule results associated with the group.  The group view list also can be used to identify the rules that did not apply to the current web page (e.g. a typical page only has 40-50 rules that apply to its content out of over 120 rules in a ruleset).  Selecting a rule result shows the elements (e.g. target resources) in the page that were associated with the rule.  Selecting element level results will highlight the element on the web page.   The sidebar allows for delayed evaluation to allow users to change the state of content (e.g. opening a mega menu) before the evaluation takes place. 

Available from Mozilla Add-on Website 
https://addons.mozilla.org/en-us/firefox/addon/ainspector-wcag/ 

#### Accessibility Bookmarklets
Bookmarklets can be added to any browser to provide visualizations of specific accessibility information that can helps people understand the functional accessibility of a web page by making hidden accessibility information visible to sighted web developers. Current Bookmarklets include:

* ARIA Landmarks
* Headings (H1-H6)
* Lists
* Images
 
Bookmarklet installation:
https://accessibility-bookmarklets.org   

### Learning Outcomes (50 words)
* Awareness of the W3C Web Content Accessibility Guidelines 2.0 Level A and AA requirements. 
* How Functional Accessibility Evaluator (FAE) reports can be used to understand the accessibility of a website.
* How AInspector WCAG reports can be used to understand the accessibility of a web page.
* How to use the Accessibility Bookmarklets to help with manual checking for accessibility.   
* Capabilities and limitations of open source tools in auditing and inspecting web accessibility
