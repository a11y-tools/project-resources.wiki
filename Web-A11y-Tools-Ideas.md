## Design Goals of the Tools

The goal of these tools is to help people understand accessibility of the resources they are building or responsible for determining the accessibility features.  The contrast with other accessibility tools that are primarily designed to identify and fix accessibility bugs.   The tools will also help people understand the use of web standards.

### Some of the ideas for the tools
* Provide information on:
   * Role
   * Accessible Name (and how computed)
   * Accessible Description (and how computed)
   * Important HTML and ARIA properties related to a role (e.g. element or collection of elements)
* Combine the visualization features of Accessibility Bookmarklets with the evaluation feedback of AInspector Sidebar
* Reporting and sharing accessibility evaluation information on a web page
* Tools looking a subsets of accessibility requirements
* Tools that can be used by people who are new to accessibility and experienced, and people with both a low level of technical knowledge and more advanced technical knowledge (NOTE: not necessarily the same tools for all these groups) 

## Types of Tools

* Structure: Headings, Landmarks & Page Titles (plus iframes)
* Links
* Form Controls
* ARIA Widgets
* Color Contrast
* Graphics (SVG, img & figure, figcaption elements)
* Keyboard (Mark ref. [ChromeLens](http://chromelens.xyz/) extension)
* Audio / Video
* Tables & Grids
* Lists

Envisioned as a combination of our Bookmarklets and AInspector WCAG:

* Some type of visualization: highlight individual elements on page
* Provide rule-based evaluation
* Listing of ARIA properties, acc. name & description, et al.

## Enhancements for AInspector WCAG

* A way to export evaluation results reports / data
  * Maybe this should be a feature of the above tools as well