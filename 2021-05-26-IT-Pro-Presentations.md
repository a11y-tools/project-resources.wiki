## Outline

* Landmarks, Headings and Title
* Color Contrast
* Disclosure Menu
* Bypass Blocks

## Landmarks, Headings and Title

## Color Contrast

### Color Palette

Using the color palette specified at [Color | Design | Brand | Office of Strategic Marketing and Branding | University of Illinois Urbana-Champaign](https://marketing.illinois.edu/brand/design/color).

Primary Colors
* Illini Blue: #13294b
* Illini Orange: #ff552e

Secondary Colors
* Industrial Blue - 2 shades: #1d58a7, #cad9ef
* Cloud (Gray) - 2 shades: #e8e9eb, #dddede

Text Colors
* #00132c (on light background)
* #ffffff (on dark background)

### SVG and High Contrast Mode

#### Accessible SVG Images

When an SVG image is used as a user interface component, if you specify the foreground color (usually 'stroke' or 'fill') as 'currentColor', it will inherit its color value from its nearest ancestor (in our case, the 'button' element).

The utility of doing this pays off in high contrast mode, which is controlled at the operating system level.

If HCM inverts the colors on a page, [for example from 'white foreground on dark background' to 'dark foreground on white background',] it will change the 'button' foreground and background colors, but it does not 'tamper' with the internal settings of SVG images.

Because 'currentColor' was used, the SVG image still renders correctly.

Search button icon (magnifying glass)

'button' element
* `color: $white`
* `background-color: $illini-blue`

'svg' image element
* `circle stroke="currentColor"`
* `rect fill="currentColor"`
