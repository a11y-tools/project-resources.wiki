## Overview [SLIDE]

Two new browser extension tools:
* Page Structure
* SkipTo Landmarks & Headings

What do they do, and why are they useful?

## The Importance of Semantic Structure [SLIDE]

### Structural Elements

#### Page Title
Describes the content or purpose of the page

```
[PRESENTER NOTES]

Page Title is included here as a structural element because the heading semantics
(hierarchical labels describing sections of content) should align with the title
of the page (especially true of the top-level headings).
```

#### Headings
Provide labels for the content sections and subsections

```
[PRESENTER NOTES]
As pointed out in WCAG 2.1 (Success Criterion 2.4.10 - Section Headings), not all
pages require headings. However, any page with content broken down into sections and
subsections (covers many pages) should have HTML headings.
```

#### Landmarks
Semantic regions such as:

| HTML Element | ARIA Role     |
| ------------ | ------------- |
| main         | main          |
| header       | banner        |
| footer       | contentinfo   |
| nav          | navigation    |
| div or form  | search        |
| aside        | complementary |

```
[PRESENTER NOTES]
As pointed out on the WebAIM page linked below, every page should have one 'main'
element, and most pages should have only one 'header' and one 'footer'. All three
of these should be top-level elements (direct children of the 'body' element).

WebAIM also warns against the overuse of 'nav' elements (or the 'navigation' role).
Generally a page should have a primary navigation region, and perhaps one or two
secondary 'nav' regions. Links in the 'footer' do not necessarily need to be enclosed
in a 'nav' element.

More than one region of the same type need unique labels so that users can tell them apart. (See this frequently with the 'navigation' role.)
```

### Benefits of Clear Semantic Structure

* All users benefit from being able to scan the headings on a page and treat them as if they were an outline or table of contents.

* Screen reader users rely heavily on navigating among pages based on the page title, and within pages among headings and landmark regions.

### Resources

* [WebAIM: Semantic Structure: Regions, Headings, and Lists](https://webaim.org/techniques/semanticstructure/)

## Page Structure for Firefox [SLIDE]

Utilize the Firefox Sidebar to display the semantic structure of a web page, including its page title, headings, and landmark regions, for web accessibility evaluation.

[DEMO]

Installation:
* [Page Structure for Firefox](https://addons.mozilla.org/en-US/firefox/addon/page-structure/)

## SkipTo Landmarks & Headings [SLIDE]

Provides keyboard access to landmark regions and headings (h1–h6) on a web page.

[DEMO]

Keyboard Shortcuts:
* [SkipTo Extension: Documentation](https://skipto.github.io/)

Installation:
* [SkipTo Landmarks & Headings for Firefox](https://addons.mozilla.org/en-US/firefox/addon/skipto/)
* [SkipTo Landmarks & Headings for Brave/Chrome](https://chrome.google.com/webstore/detail/skipto-landmarks-headings/fjkpbfcodhflpdildjbmdhhmcoplghgf)

## Differences between the two extensions [SLIDE]

* Page Structure lists all headings and landmarks on a page. Its purpose is for manual checking of the semantic structure of a page.
    * Does the page title accurately describe what is found on the page?
    * Are headings used, and do they properly label the content sections? Are they used in the proper order?
    * Are landmarks used to identify the important regions on a page?

* SkipTo Landmarks & Headings is an assistive technology. It enables easy and efficient navigation with the page to its headings and important landmark regions.
    * Heading levels displayed are configurable. By default, only h1 through h3 are shown. Through user preferences you can change this to a depth of h2 (minimum) to h6 (maximum depth).
    * Not all landmarks are shown. The extension will alway list the following landmark roles: 'main', 'search', 'navigation', and 'contentinfo'. You can toggle on or off the display of 'complementary' landmarks ('aside' element).
