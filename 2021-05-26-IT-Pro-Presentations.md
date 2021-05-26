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

When the foreground (usually 'stroke' or 'fill') color is specified as 'currentColor', the SVG image will inherit the foreground color from its nearest ancestor.

The utility of doing this pays off in high contrast mode. If the operating systems inverts the colors, for example from white and dark blue background to dark color on white background, the image renders correctly.

Search button icon (magnifying glass)

'button' element
* `color: $white`
* `background-color: $illini-blue`

'svg' image element
* `circle stroke="currentColor"`
* `rect fill="currentColor"`
