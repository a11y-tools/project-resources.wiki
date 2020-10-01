## At Least a 1 pixel border for ARIA widget boundaries

### Visual styling identifies widget boundaries

Visual styling is used to identify interactive elements on a web page, for example buttons typically have a solid background with text or icon indicating its function. The two basic CSS properties used create the background are CSS `border` and `background` properties. When the border color is the same as the background color the user in the default rendering cannot distinguish between the border and background, they look contiguous, so often designers and developers choose not to define a border and just use background.  

### Borders are visible in high contrast modes

The difference between defining a border and not defining a border becomes apparent when high contrast modes of operating systems are enabled.  When high contrast mode is enabled in windows the background color will be changed by the operating system to a predefined color, typically black or white depending on user preferences.  The border will also be changed to color chosen for rendering text content.  If a border was defined it will now be visible, even if it had a value of `transparent`.  In the case of a button, if no border was defined it will look like the text or icon is just floating and the user would not be able to identify the target area of the button.  So it is important to define a 1 pixel border to define the outline of the widget.  

### Container Widgets should have border

For more complex widgets link a menu the menu container should also have a 1 pixel border and each of the menuitem a 1 pixel border with at least 1 pixel of space between the border so they will not be touching (e.g. making them less distinguishable visually) in high contrast modes. For visual esthetics the border will often have the same color as the background color for the widget, so typically most users would not be able to tell there is a border in the default rendering.  

Examples:

* [Simple Button](https://w3c.github.io/aria-practices/examples/button/button.html)
* [Menu Button for Links](https://raw.githack.com/w3c/aria-practices/issue1399-menubutton-updates/examples/menu-button/menu-button-links.html)
* [Menubar for navigation](https://w3c.github.io/aria-practices/examples/menubar/menubar-navigation.html)
 
## Focus styling of a ARIA widget

### Keyboard Focus Styling

User concerns:

1. By just looking at the page, how easy is it to identify the interactive element with keyboard focus.  If keyboard focus styling is two subtle, it will be hard especially for a person with a visual impairment to find the element with keyboard focus. 
1. How easy is it to follow changes in keyboard focus (e.g. when the tab key is pressed)
1. The consistency of focus styling on the page.
1. Information on keyboard interaction available (e.g. basically are cursor keys supported)

Design recommendations:

* Focus styling of widgets, form controls and links is only visible when an interactive element has focus.  This maybe obvious, but it may be useful in giving designers permission in pushing visual design rules to make keyboard focus more salient to users.    
* Borders or an outline is the primary way to indicate keyboard focus styling, traditionally using the CSS `outline` property.  This is really important for high contrast modes.
* The border or outline color should be different than the background color and meet WCAG color contrast requirements for the text content contrast. 
* CSS 'outline` property has limited styling capabilities and its rendering is dependent on values of other CSS properties making it invisible or clipped in some situations.  The outline property is also visible in high contrast modes. 
* Changing the background color is an important way to make the widget with focus stand-out on a page from other interactive elements.  Just remember that in high contrast mode the background color change will not be visible. 
* Borders or an outline for focus styling [should be at least 1 pixel larger](https://www.w3.org/TR/WCAG22/#focus-appearance-minimum) than the default border width of a widget.  Would recommend 2 pixel difference if possible, based on latest [WCAG 2.2 focus styling requirements](https://www.w3.org/TR/WCAG22/#focus-appearance-enhanced).
* The border should also be adjusted for a container widget when one of its child widgets receives focus, see [toolbar example](https://w3c.github.io/aria-practices/examples/toolbar/toolbar.html) or [menubar example](https://w3c.github.io/aria-practices/examples/menubar/menubar-navigation.html). 
* Icons can be used to indicate cursor key support, like chevrons or arrows to indicate a pull down menu.
* Icons styling should also change when the associated element has focus.  If SVG is used for the icon use the value 'currentColor' for the `fill` and `stroke` properties to synchronize the color of the text with the color of the icon.  In high contrast mode the color of the icon will then stay synced with the hiigh contrast colors used for text. 

### Using the `border` versus `outline` property for focus styling

<table>
<caption>
Advantages and Disadvantages of <code>border</code> and <code>outline</code> Properties
</caption>
<thead>
<tr>
<th scope="col">Property</th>
<th scope="col">Advantages</th>
<th scope="col">Disadvantages</th>
</tr>
</thead>
<tbody>
<tr>
<th scope="row"><code>outline</code></th>
<td>
  <ul>
    <li>Simplest method, since it does not effect the dimensions of the widget.</li>
    <li>`outline-offest` can be used to change some spacing.</li>
  </ul>
</td>
<td>
  <ul>
    <li>Outline border can be clipped or disappear in some cases like tables or elements with CSS properties that  cause elements to overlap.</li>
    <li>Limited ability to style.</li>
    <li>NOTE: Often disabled by many reset sylesheets, so must define in author CSS.</li>
  </ul>
</td>
</tr>

<tr>
<th scope="row"><code>border</code></th>
<td>
  <ul>
    <li>More consistent rendering between browsers.</li>
    <li>Can use `border-radius` to create rounded corners, which is useful for some visual themes.</li>
  </ul>
</td>
<td>
  <ul>
    <li>Changes in border width requires adjustments in margins or padding to maintain the current size of a widget.</li>
  </ul>
</td>
</tr>

</tbody>
</table>

## Hover Styling

* There are no WCAG requirements for styling hover for interactive elements. 
* Hover styling has similar requirements as focus styling, but since the styling will be visible to a lot of users as the move a pointer across a page.  The styling of focus is different since many users do not use keyboard navigation.
* The border or outline color does not need to be different than the background color if the background color is changing as a part of hover.  This is to make the hover styling a little different from focus styling, but still allow the border change on hover to be seen in high contrast modes.



