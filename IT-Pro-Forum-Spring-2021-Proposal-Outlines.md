## Using FAE for Website Accessibility Evaluation

### Format
Presentation

### Presenters
* Jon Gunderson
* Nicholas Hoyt

### Title (12 Words)
Using FAE for Website Accessibility Evaluation

### Summary

Participants will learn how to use free and open source tools, developed here at Illinois over the past 16 years, to evaluate and understand the accessibility of entire websites, based on the requirements of the W3C Web Content Accessibility Guidelines (WCAG) 2.0 Level A and AA requirements.

Participants are encouraged to bring and use their own devices during the presentation to analyze websites of their choice using FAE. The presentation will use the results of participants' evaluations to discuss how the tools provide information on accessibility as well as their capabilities and limitations.

Participants will be encouraged to participate in a monthly open source web accessibility tools user group meeting to ask questions, provide feedback on current tools and help plan the next generation of tools developed here at Illinois.

### Details

The Functional Accessibility Evaluator (FAE) 2.1 is designed to evaluate the pages of an entire website. FAE 2.1 uses a server based browser emulator (e.g. HTMLUnit based utility) to generate the same DOM as a desktop browser and then run the OpenAjax Accessibility Evaluation Library on the DOM after “onload” scripting is completed.

FAE 2.1 provides accessibility information on individual pages and summaries across all of the pages in the website. The summaries provide evaluation results at the individual rule level as well as for various groupings of rules (e.g. WCAG Guidelines or Rule Categories). These results are not limited to programmatic evaluation of Pass or Fail, but also include Manual Check recommendations and guidance.

Broadly speaking, FAE is designed to allow developers and auditors to estimate the accessibility of the pages in an entire website to verify implementation of accessibility features or identify areas of the website that need additional work.

Functional Accessibility Evaluator 2.1: http://fae.illinois.edu/

More information about the Open Source Web Accessibility Tools User Group can be found at: https://accessibleit.disability.illinois.edu/open-source-tools-user-group/

### Learning Outcomes (50 words)

* Awareness of the W3C Web Content Accessibility Guidelines 2.0 Level A and AA requirements.
* How Functional Accessibility Evaluator (FAE) reports can be used to understand the accessibility of a website.
* Capabilities and limitations of open source tools in auditing and inspecting web accessibility.

### Presentation Outline

#### Introduction

#### Functional Accessibility Evaluator 2.1

#### Open Source Web Accessibility Tools Group

## Using AInspector WCAG and Bookmarklets for Web Page Evaluation

### Summary

Participants will learn how to use free and open source tools, developed here at Illinois over the past 16 years, to evaluate and understand the accessibility of individual pages based on the requirements of the W3C Web Content Accessibility Guidelines (WCAG) 2.0 Level A and AA requirements.

Participants are encouraged to bring and use their own laptop computer during the presentation to analyze pages of their choice using AInspector WCAG. The presentation will use the results of participants evaluations to discuss how the tools provide information on accessibility as well as their capabilities and limitations.

The session will also demonstrate manual testing for headings and landmarks using the Accessibility Bookmarklets. Participants will be encouraged to participate in a monthly open source web accessibility tools user group meeting to ask questions, provide feedback on current tools and help plan the next generation of tools developed here at Illinois.

### Details

#### AInspector WCAG for Firefox

AInspector WCAG is a Firefox extension to evaluate the live DOM using the OpenAjax Accessibility Evaluation Library. It is very important to evaluate the live DOM in web applications and application frameworks like React since the DOM can change based on user input or external events without reloading the page.

A top level sidebar view consists of a summary of rule results, the number of rules that resulted in a violation, warning, manual check or pass, organized by WCAG Guidelines or Rule Categories. Selecting one of the groups (e.g. a specific WCAG Guideline or Rule Category) in the summary view changes the view to the list of rule results associated with the group.

The summary view of rule groups can also be used to identify the rules that did not apply to the current web page (e.g. a typical page only has 40-50 rules that apply to its content out of over 120 rules in a ruleset). Selecting a rule result shows the elements (e.g. target resources) in the page that were associated with the rule. Selecting element level results will highlight the element on the web page.

Available from Mozilla Add-on Website https://addons.mozilla.org/en-us/firefox/addon/ainspector-wcag/

#### Accessibility Bookmarklets

Bookmarklets can be added to any browser to provide visualizations of specific accessibility information that can help people understand the functional accessibility of a web page by making hidden accessibility information visible to sighted web developers. Current Bookmarklets include:

* ARIA Landmarks
* Headings (H1-H6)
* Lists
* Images
* Forms

Accessibility Bookmarklets installation: https://accessibility-bookmarklets.org

### Learning Outcomes (50 words)

* Awareness of the W3C Web Content Accessibility Guidelines 2.0 Level A and AA requirements.
* How AInspector WCAG reports can be used to understand the accessibility of a web page.
* How to use the Accessibility Bookmarklets to help with manual checking for accessibility.
* Capabilities and limitations of open source tools in auditing and inspecting web accessibility.

### Presentation Outline

#### Introduction

#### AInspector WCAG for Firefox

#### Accessibility Bookmarklets

#### Open Source Web Accessibility Tools Group
