_I'd like to move this into a proper matrix where we can list implementer feedback and support, but for now here's a basic list of what is new in SVG 2._

_Note: this list is still being built and is incomplete._

API Changes
* Added "length" attribute and indexed property access to all list interfaces.
* Replace SVGMatrix with DOMMatrix or DOMMatrixReadOnly
* Replace SVGRect with DOMRect or DOMRectReadOnly
* Replace SVGPoint with DOMPoint or DOMPointReadOnly

Markup Changes
* Allow the script element anywhere
* Add crossorigin attribute to the image and script elements


Graphical Features
* Inclusion of audio and video elements
* Mesh gradients
* Hatch path paint server
* Marker auto-start-reverse
** Has implementations in Firefox, WebKit, Blink, and Inkscape
* Complete overhaul of text layout
** Todo: enumerate
* z-index support
* SVG Root and foreignObject are no longer overflow:hidden by default
* Allow scroll bars to be shown for overflow:auto in special cases
* Allow scroll bars when overflow:scroll is set on svg elements