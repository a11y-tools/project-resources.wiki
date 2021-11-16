## Present
* Nicholas Hoyt
* Jon Gunderson

## Agenda
* Updates to issues related to Illinois Web Toolkit
  * Processing accessibility issues raised
  * A review process for new custom elements during design and deployment
* Updating AInspector WCAG
  * Fix problems with evaluation not updating automatically with changes in tabs or following links
  * Adding a way to export reports
  * Make sure `copy selected text` works within all results content
* Updating Evaluation Library
  * Added support for `shadowRoot` DOM in custom elements 
  * Added support for `attachedNodes` in `slot` elements
  * Need to update Widget 16 rule to report only `closed` shadowRoot DOMs
  * Need to create a rule for SVG elements
    * `aria-hidden` is the same as `alt=""` for `img` elements
    * Accessible name computed from `title` element, `aria-label` or `aria-labelledby`.
  * Need to create test cases for new features 