## Present
* Nick Hoyt
* Jon Gunderson

## Agenda
* A11yFirst goals

## A11yFirst Goals

### CKEditor Plugins
| Feature  | Status | Notes | Next Steps |
|---|---|---|---|
| A11yFirst Help | CSS fixes or A11yFirst Skin | Editorial review of documentation and CSS dependencies | Submit to CKEditor |
| Heading/Paragraph  | CSS and Menu fixes or A11yFirst Skin | Conditional support for help link  | Submit to CKEditor |
| Styles Combo  | CSS and Menu fixes or A11yFirst Skin  |  Conditional support for help link  |  Submit to CKEditor |
| A11yLink  | CSS fixes or A11yFirst Skin   | Conditional support for help link | Submit to CKEditor |
| A11yImage  | design/testing  | Review current design goals | ?? |

### Drupal Module
| Feature  | Status  | Notes  | Next Steps |
|---|---|---|---|
| A11yFirst Help | done | same as previous table | Add to A11yFirst Drupal Module |
| Heading/Paragraph  | done | same as previous table  | Add to A11yFirst Drupal Module |
| Styles Combo  | done | same as previous table  | Add to A11yFirst Drupal Module |
| Drupal A11yLink  | test in Drupal 8  | If it works just include in Module | Add to A11yFirst Drupal Module |
| Drupal A11yImage  | design and integration issues | Other modules support inserting images and many configuration issues, some don't even prompt for image properties (needs more work) | ?? |

### Image Plugin Design Modifications
* Move URL field to first position
* Remove the "Informative" vs. "Decorative" radio buttons
* If "Alternative Text" is left empty, display confirm dialog
* Do all of the validation testing we're currently doing

#### Long Description
* Label is a question: "Is there a long description of this image in the document?"
* Select from the following answers:
  * "No"
  * "Yes, before the image"
  * "Yes, after the image"
  * "Yes, before and after the image"
