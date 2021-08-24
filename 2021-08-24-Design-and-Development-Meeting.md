## Present
* Nicholas Hoyt
* Jon Gunderson

## Agenda (Draft)
* Update on changes to [A11y Evaluation Library](https://github.com/ainspector/a11y-evaluation-library) 
  * Updated Widget rule references to use ARIA 1.2 spec, ARIA Authoring Practices, MDN resources for ARIA and Web Foundation references for ARIA.
  * Updated regression tests based on ARIA 1.2 changes
  * Fixed bugs in WIDGET 7 rule on owned elements
  * Fixed bugs in WIDGET 8 rule related to being owned by another element
  * Fixed bugs in WIDGET 9 rule related to having required parent roles
  * Fixed bugs in WIDGET 10 rule related to range control attributes
  * Changed WIDGET 13 to test for name prohibitied requirement (from prohibiting any ARIA markup and this original rule was not included in any rulesets)
  * Added HTML 3 rule to support W3C ARIA in HTML specification
  * Added WIDGET 15 rule to test for use of deprecated ARIA states and properties on selected roles
  * Added WIDGET 16 rule to raise awareness of web components being user on a page and the need for manual checking
* SkipTo Extension
  * Adding options to show additional landmark roles:
    * `complementary`
    * `contentinfo`
    * `banner`
  * Other updates or changes?
* SkipTo documentation
  * [SkipTo website](https://skipto.disability.illinois.edu/)
  * [Accessible IT Group website](https://accessibleit.disability.illinois.edu/skip-to-chrome-and-firefox-extensions/)
  * Extension websites
    * [Chrome Extension](https://chrome.google.com/webstore/detail/skip-to-landmarks-and-hea/fjkpbfcodhflpdildjbmdhhmcoplghgf)
    * [Firefox Extension](https://addons.mozilla.org/en-US/firefox/addon/skipto/)
  * [Extension repository wiki](https://github.com/skipto/extension/wiki)

[Added by NH]
* New projects other than browser extensions
  * disclosure menu library using web components
