## At Least a 1 pixel border for ARIA widget boundaries

### Visual styling identifies widget boundaries

Visual styling is used to identify interactive elements on a web page, for example buttons typically have a solid background with text or icon indicating its function. The two basic CSS properties used create the background are CSS `border` and `background` properties. When the border color is the same as the background color the user in the default rendering cannot distinguish between the border and background, they look contiguous, so often designers and developers choose not to define a border and just use background.  

### Borders are visible in high contrast modes

The difference between defining a border and not defining a border becomes apparent when high contrast modes of operating systems are enabled.  When high contrast mode is enabled in windows the background color will be changed by the operating system to a predefined color, typically black or white depending on user preferences.  The border will also be changed to color chosen for rendering text content.  If a border was defined it will now be visible, even if it had a value of `transparent`.  In the case of a button, if no border was defined it will look like the text or icon is just floating and the user would not be able to identify the target area of the button.  So it is important to define a 1 pixel border to define the outline of the widget.  

### Container Widgets should have border

For more complex widgets link a menu the menu container should also have a 1 pixel border and each of the menuitem a 1 pixel border with at least 1 pixel of space between the border so they will not be touching (e.g. making them less distinguishable visually) in high contrast modes. For visual esthetics the border will often have the same color as the background color for the widget, so typically most users would not be able to tell there is a border in the default rendering.  

## Focus styling of a ARIA widget

### Basic Principles of Focus Styling

People using keyboard navigation want basically two things from keyboard focus styling:

1. By just looking at a page can they identify the interactive element with keyboard focus.  If keyboard focus stylinh is two subtle, it will be hard especially for a person with a visual impairment to find keyboard focus. 
1. It is easy to follow keyboard focus changes (e.g. when the tab key is pressed) and focus styling is consistent on the page.


* Focus styling of widgets, form controls and links is only visible when an interactive element has focus
*  
