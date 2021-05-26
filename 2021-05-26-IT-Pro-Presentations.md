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

1. Applies to *inline* SVG images
1. `currentColor` CSS value specified on `stroke` or `fill` attribute of inline SVG image

Under certain conditions (relatively simple SVG graphic with only a few colors — mainly foreground and background, and the image is something users interact with), using `currentColor` can be advantageous.

In our case, the search button icon and the `chevron` images in menu buttons and menu links met these requirements. The background color is unspecified for these images (i.e. transparent, picks up the color of its parent).

The `currentColor` value means that the color is inherited from its closest ancestor (e.g. parent element).

```
<svg ...>
  <title>Search</title>
  ...
  <circle stroke="currentColor" ...></circle>
  ...
 </svg>
```
When high contrast mode is used and a color scheme is chosen that inverts the colors on the page, the background color will appear to change as it would with any type of image with a transparent background (e.g. PNG).

Because the foreground color for these images is specified as `currentColor`, it will inherit the new foreground color of the HCM scheme.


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
