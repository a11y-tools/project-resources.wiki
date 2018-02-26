## Present
* Nick Hoyt
* Jon Gunderson

## Agenda
* Changes to a11ylink
* a11yimage plug-in design

## Changes to a11yLink
* Move checkbox for "URL as Display Link" to below URL text boxes
* Add checkbox to "E-mail" Link Type option: "Use E-Mail Address as Display Text"
* Bugs in current a11yLink
  * The selection of Link Type breaks testing logic
  * When URL is empty and their is Display Text the Display Text warning should not occur 
  * The logic needs to check the "Link Type":
    * "Link to Anchor": When no anchors are available, disable OK button
    * "Link to Anchor": When an anchor is selected and their is no display text, then prompt for display text
    * "E-mail": The logic for testing should look at e-mail address, rather than URL.
    * "E-mail": Dialog box message "For accessibility reasons the E-Mail Address is considered a poor choice as the Display Text for the link.  You can override this warning by selecting 'Use E-Mail Address as Display Text'.

## a11yimage Plug-in
* Image Select Box
  * Decorative image (no ALT text)
  * Simple image
  * Complex Image
    * Description Options (only when complex image is selected)
      * Description follows image
      * Description precedes image
      * Image is "embedded in or surrounded by" description
      * Description is included in table row  