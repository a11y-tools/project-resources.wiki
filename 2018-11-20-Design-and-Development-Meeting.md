## Present
* Nicholas Hoyt
* Jon Gunderson

## Agenda
* Next steps with A11yFirst for Drupal
* Documentation for AInsepctor WCAG

## Next Steps with A11yFirst for Drupal
* Source code management (Nick)
  * Update repository name from 'drupal-plugin' to 'drupal-module'
  * Create a archive branch called 'archive/jason-proctor' or a tag with version 0.1 annotated, original version created by Jason Proctor
* Help System (proposed architecture by Nick)
  * Each plugin would have a content folder that contains (1) `help-en.md`, (2) `SetLang.js` and (3) `build.sh`.
  * The `help-en.md` file would contain the markdown-formatted help content.
  * The `SetLang.js` would have all of the other settings that are not part of the help content, plus a placeholder such as `HELPCONTENT`.
  * The `build.sh` script would process the `SetLang.js` file by replacing the `HELPCONTENT` placeholder with the output of running the `showdown` processor on the `help-en.md` content and then copy the result to the `lang` folder as `en.js`.
* The global help system could work in a similar fashion to its current architecture, but would get its content from the individual plugin `content/help-en.md` files, and its `show` method would be modified so that if the help topic's corresponding plugin is installed, it would show that content, otherwise it would show generic content that was not plugin-specific, but still offered guidelines on that particular accessibility topic.
* CSS for styling the CKEditor UI Components (Jon)
