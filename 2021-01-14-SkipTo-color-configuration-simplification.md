## Present
* Nicholas Hoyt
* Jon Gunderson

## Agenda
* URL slug for the SkipTo WordPress Plugin
* Color configuration simplification

## 404 Page custom placeholder
* Custom field for placeholder text for search box
  
## Moving Code Control from PayPal to Illinois
* First step ask PayPal their interest in further use and development of SkipTo
* Ask to move repository from a PayPal to an Illinois sponsored repository
* We plan to setup our own CDN for delivering the script
* PayPal would retain original attribution

## SkipTo WordPress Plugin Name and URL Slug
* Existing SkipTo WordPress Plugin URL slug: skip-to
* Options:
  * Work with PayPal to update the existing Plugin
  * Create a new WordPress plugin
    * Possible Names:
       * Skip To 3
       * Skip To 3 to ByPass Blocks
       * Illinois SkipTo
       * Skip To Content
       * Others???
    * Possible URL slugs:
      * skip-to-3
      * a11y-skip-to-3
      * illinois-skip-to
      * skip-to-content
      * skip-to-content-menu
      * skip-to-content-links
      * skip-to-content-links-menu
      * a11y-skip-to-content
      * a11y-skip-to-content-menu
      * a11y-skip-to-content-links
      * a11y-skip-to-content-links-menu
      * Others???
  

## Color configuration simplification
* Currently 13 color configuration options
* Goal is to reduce to 4 or 5 color options

### Default Theme
```
  'default': {
    positionLeft: '46%',
    buttonColor: '#1a1a1a',
    buttonBackgroundColor: '#eeeeee',
    buttonBorderColor: '#eeeeee',
    buttonFocusColor: '#000000',
    buttonFocusBackgroundColor: '#dcdcdc',
    buttonFocusBorderColor: '#1a1a1a',
    menuBackgroundColor: '#eeeeee',
    menuBorderColor: '#1a1a1a',
    menuitemColor: '#1a1a1a',
    menuitemBackgroundColor: '#eeeeee',
    menuitemFocusColor: '#eeeeee',
    menuitemFocusBackgroundColor: '#1a1a1a',
    menuitemFocusBorderColor: '#1a1a1a',
  },
```

### Illinois Theme

```
'illinois': {
  positionLeft: '46%',
  buttonColor: '#00132c',
  buttonBackgroundColor: '#dddede',
  buttonBorderColor: '#dddede',
  buttonFocusColor: '#00132c',
  buttonFocusBackgroundColor: '#cad9ef',
  buttonFocusBorderColor: '#ff552e',
  menuBackgroundColor: '#cad9ef',
  menuBorderColor: '#ff552e',
  menuitemColor: '#00132c',
  menuitemBackgroundColor: '#cad9ef',
  menuitemFocusColor: '#eeeeee',
  menuitemFocusBackgroundColor: '#00132c',
  menuitemFocusBorderColor: '#ff552e',
},
```

### Illinois Theme: Sorted by Color

```
buttonColor                     #00132c
buttonFocusColor                #00132c
menuitemColor                   #00132c
menuitemFocusBackgroundColor    #00132c
buttonFocusBackgroundColor      #cad9ef
menuBackgroundColor             #cad9ef
menuitemBackgroundColor         #cad9ef
buttonBackgroundColor           #dddede
buttonBorderColor               #dddede
menuitemFocusColor              #eeeeee
buttonFocusBorderColor          #ff552e
menuBorderColor                 #ff552e
menuitemFocusBorderColor        #ff552e
```

### Generic color labels: first draft

```
* menu text color                   #00132c    $default-text-color
* menu background color             #cad9ef    $industrial-blue-3
* menuitem focus text color         #eeeeee
* menuitem focus background color   #00132c    $default-text-color (may want to use $illini-blue)

* focus border color                #ff552e    $illini-orange
* button text color                 #555555    $dark-gray
* button background color           #dddede    $light-gray
```
