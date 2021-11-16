## Present
* Nicholas Hoyt
* Jon Gunderson

## Agenda
* Updates or additions to agenda
* Purchasing a new MacBook Pro laptop 
  * Current laptop will not update to latest macOS needed for testing
* Review [17 November agenda](https://github.com/a11y-tools/user-group/wiki/2021-11-17-Open-Source-Web-Accessibility-Tools-User-Group-Meeting) for the Open Source Tools Group meeting tomorrow
* Updates to issues related to Illinois Web Toolkit
  * Processing accessibility issues raised
  * A review process for new custom elements during design and deployment
* Updating AInspector WCAG
  * Fix problems with evaluation not updating automatically with changes in tabs or following links
  * Adding a way to export reports
  * Make sure `copy selected text` works within all results content
* Updating Evaluation Library
  * Created new branch [custom-elements-templates](https://github.com/ainspector/a11y-evaluation-library/tree/custom-elements-templates)
  * Added support for `shadowRoot` DOM in custom elements 
  * Added support for `attachedNodes` in `slot` elements
  * Changes created issues with a few rules (investigating):
    * Landmark 4, 5, 8 and 9
    * Widget 13
  * Need to update Widget 16 rule to report only `closed` shadowRoot DOMs
  * Need to create a new rule for SVG elements
    * `aria-hidden="true"` is the same as `alt=""` for `img` elements
    * Accessible name computed from `title` element, `aria-label` or `aria-labelledby`.
  * Need to create test cases for new features 

## References
* [il nav section · a11y-tools/web-toolkit Wiki](https://github.com/a11y-tools/web-toolkit/wiki/il-nav-section)
* [Toolkit Navigation Sections](https://cdn.brand.illinois.edu/toolkit/dev/examples/components/navigation/sections/index.html)
* [ACES / Research / Safety | CDN Branding Example](https://cdn.brand.illinois.edu/toolkit/dev/examples/pages/aces-research-safety/index.html)
* [Disclosure Pattern | WAI-ARIA Authoring Practices 1.2](https://w3c.github.io/aria-practices/#disclosure)
* [Example Disclosure Navigation Menu | WAI-ARIA Authoring Practices 1.2](https://w3c.github.io/aria-practices/examples/disclosure/disclosure-navigation.html)
* [Example Disclosure Navigation Menu with Top-Level Links | WAI-ARIA Authoring Practices 1.2](https://w3c.github.io/aria-practices/examples/disclosure/disclosure-navigation-hybrid.html)