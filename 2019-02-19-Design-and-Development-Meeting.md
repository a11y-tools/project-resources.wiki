## Present
* Nick Hoyt
* Jon Gunderson

## Agenda
* A11yFirst CSS

## `a11yheading/plugin.js` changes (Nick)
* Add conditional code to load the "override.js" script on versions older than 4.11 
* Update "override.js" to use latest code 
* Change the format_tags to use the same default logic as headings

## a11yfirst plugin configuration options
* a11yheading: paragraph formats
* lang property: list of languages correspond to `lang/en*`
* a11yimage: `editor.config.a11yimage_prefillDimensions` 
 
## `a11yfirst-help.js` 
* Consider moving `buttonStyleNormal` CSS on line 11 to CSS 
* `buttonStyleExtraMarginTop` CSS on line 12 would just have the margin change or maybe could have a class 