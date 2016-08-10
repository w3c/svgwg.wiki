_Do not edit this page directly. Instead, see https://github.com/nikosandronikos/svg2-info/tree/master_

***

_I'd like to move this into a proper matrix where we can list implementer feedback and support, but for now here's a basic list of what is new in SVG 2._

_Note: this list is now mostly complete, but is still being tidied up_

This list:
* Tries to describe new features and new behaviours
* Does not list features moved from one SVG spec to another (e.g. SVG Tiny 1.2 to SVG 2)

## New graphics features
* Mesh gradient shape element (<a href="https://svgwg.org/svg2-draft/shapes.html#MeshElement">'mesh'</a>) and paint server (<a href="https://svgwg.org/svg2-draft/pservers.html#MeshGradientElement">'meshgradient'</a>)
* <a href="https://svgwg.org/svg2-draft/pservers.html#HatchElement">'hatch'</a> element - a new paint server for generating hatches with SVG paths
* 'context-fill' and 'context-stroke' values for <a href="https://svgwg.org/svg2-draft/painting.html#TermFill"><a href="https://svgwg.org/svg2-draft/painting.html#FillProperty">'fill'</a></a> and <a href="https://svgwg.org/svg2-draft/painting.html#TermStroke"><a href="https://svgwg.org/svg2-draft/painting.html#StrokeProperty">'stroke'</a></a>
  These allow, for example, <a href="https://svgwg.org/svg2-draft/painting.html#MarkerElement"><a href="https://svgwg.org/svg2-draft/painting.html#Markers"><a href="https://svgwg.org/svg2-draft/painting.html#MarkerProperty">'marker'</a></a></a> elements to inherit the stroke color.
* New value 'auto-start-reverse' for the 'orient' attribute of the <a href="https://svgwg.org/svg2-draft/painting.html#MarkerElement"><a href="https://svgwg.org/svg2-draft/painting.html#Markers"><a href="https://svgwg.org/svg2-draft/painting.html#MarkerProperty">'marker'</a></a></a> element.
  Has implementations in Firefox, WebKit, Blink, and Inkscape.
* Path features:  
  * Allow closepath commands 'Z' and 'z' to fill in missing <a href="https://svgwg.org/svg2-draft/paths.html#PathData">'path data'</a> from previous commands
  * Added bearing path commands 'B' and 'b' to <a href="https://svgwg.org/svg2-draft/paths.html#PathData">'path data'</a>
  * New <a href="https://svgwg.org/svg2-draft/painting.html#TermLineJoinShape">'line join shape'</a> definitions - 'miter-clip' and 'arcs'
* Support z-index on all SVG elements and define how SVG creates <a href="https://svgwg.org/svg2-draft/render.html#TermStackingContext">'stacking contexts'</a> 
* non-scaling-size, non-rotation, and fixed-position as options for the <a href="https://svgwg.org/svg2-draft/coords.html#VectorEffectProperty">'vector-effect'</a> attribute
* <a href="https://svgwg.org/svg2-draft/painting.html#PaintOrderProperty">'paint-order'</a> property to control stroke and fill drawing order
* Allow <a href="https://svgwg.org/svg2-draft/painting.html#Markers">'markers'</a> on all shapes 
* Allow scroll bars when the <a href="https://svgwg.org/svg2-draft/render.html#OverflowAndClipProperties">'overflow'</a> property is set to scroll on <a href="https://svgwg.org/svg2-draft/struct.html#SVGElement">'svg'</a> elements
* Allow control of the radius of focal <a href="https://svgwg.org/svg2-draft/shapes.html#CircleElement">'circle'</a> on the <a href="https://svgwg.org/svg2-draft/pservers.html#RadialGradientElement">'radialGradient'</a> element
* extend getBBox() method of <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGGraphicsElement">'SVGGraphicsElement'</a> with an argument that controls inclusion of the fill or the stroke

## Text changes
* CSS based multi-line text for <a href="https://svgwg.org/svg2-draft/text.html#TermTextContentElement">'text content elements'</a>:
  1. text area is contrained using <a href="https://svgwg.org/svg2-draft/text.html#InlineSizeProperty">'inline-size'</a>
  2. SVG creates a <a href="https://svgwg.org/svg2-draft/text.html#TermContentArea">'content area'</a> and defers to CSS to perform layout within that area
* Support text in a shape using the <a href="https://svgwg.org/svg2-draft/text.html#TextShapeInside">'shape-inside'</a> and <a href="https://svgwg.org/svg2-draft/text.html#TextShapeSubtract">'shape-subtract'</a> properties
* Text on a path changes:
    * allow <a href="https://svgwg.org/svg2-draft/text.html#TextPathElement">'textPath'</a> element to directly specify path data through the path attribute
    * Allow referencing basic shapes from <a href="https://svgwg.org/svg2-draft/text.html#TextPathElement">'textPath'</a> element
    * Add 'side' attribute to <a href="https://svgwg.org/svg2-draft/text.html#TextPathElement">'textPath'</a> to enable control of which side of the path text is placed on
* Font features (alternative glyphs, <a href="https://svgwg.org/svg2-draft/text.html#FontVariantProperty">'font-variant'</a>, etc.)
* Support @font-face rules on <a href="https://svgwg.org/svg2-draft/text.html#TextElement">'text'</a> element
* masks, filters and other graphics effects may now be applied to <a href="https://svgwg.org/svg2-draft/text.html#TextElement">'tspan'</a> and <a href="https://svgwg.org/svg2-draft/text.html#TextPathElement">'textPath'</a> elements
* support ::first-letter & ::first-line pseudo selectors on <a href="https://svgwg.org/svg2-draft/text.html#TextElement">'text'</a> element
* WOFF font support now required

## Use element changes
* <a href="https://svgwg.org/svg2-draft/struct.html#UseElement">'use'</a> element now defined in terms of Web Components
  * <a href="https://svgwg.org/svg2-draft/struct.html#UseElement">'use'</a> elements may now reference an entire document
  * <a href="https://svgwg.org/svg2-draft/struct.html#UseElement">'use'</a> element <a href="https://svgwg.org/svg2-draft/struct.html#TermShadowTree">'shadow tree'</a> now consist of actual <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGElement">'SVGElement'</a> objects in a proper
    shadow DOM node tree, not <a href="https://svgwg.org/svg2-draft/struct.html#InterfaceSVGElementInstance">'SVGElementInstance'</a> pseudo-nodes.
  * Events bubbling out of a <a href="https://svgwg.org/svg2-draft/struct.html#UseElement">'use'</a> element shadow tree must follow the shadow DOM re-targetting rules.
  * Styles rules are resolved independently for clones versus the referenced graphics
  * Some interactive animations are now triggered independently on the shadow content vs the referenced graphics.
  * Never-rendered elements will now have a computed style of display: none
  * The shadow tree must now have a <a href="https://www.w3.org/TR/shadow-dom/#the-shadowroot-interface">'ShadowRoot'</a> object, and implement extra functionality from shadow DOM specs.
  * All elements in a subtree must now be cloned, not only graphics elements.
  * The shadow tree has scoped stylesheets.
  * Symbol elements can have <a href="https://svgwg.org/svg2-draft/geometry.html#XProperty">'x'</a>/<a href="https://svgwg.org/svg2-draft/geometry.html#YProperty">'y'</a>/<a href="https://svgwg.org/svg2-draft/geometry.html#Sizing">'width'</a>/<a href="https://svgwg.org/svg2-draft/geometry.html#Sizing">'height'</a> properties.

## Accessibility
* Include WAI-ARIA attributes and define semantics
* Change role mapping for the ‘a’ element to depend on whether it is actually a valid link.

## Internationalisation
* ordering of 'systemLanguage' preferences follows SMIL allowReorder definition
* Add 'lang' attribute to replace xml:lang'

## Interactivity
* Require user agents that support <a href="https://svgwg.org/specs/integration#processing-modes">'interaction'</a> to include :focus and ::selection styles.
* 'clip' and <a href="https://svgwg.org/svg2-draft/render.html#OverflowAndClipProperties">'overflow'</a> no longer ignored when SVG document referenced via <a href="https://svgwg.org/svg2-draft/embedded.html#ImageElement">'image'</a>
* Allow <a href="https://svgwg.org/svg2-draft/coords.html#TermBoundingBox">'bounding box'</a> area to be used for <a href="https://svgwg.org/svg2-draft/interact.html#PointerEventsProperty">'pointer-events'</a> via the 'bounding-box' value
* Replace SVG specific events with common equivalents

## Document structure changes
* <a href="https://svgwg.org/svg2-draft/struct.html#UnknownElement">'unknown'</a> elements are treated as a <a href="https://svgwg.org/svg2-draft/struct.html#GElement">'g'</a> or <a href="https://svgwg.org/svg2-draft/text.html#TextElement">'tspan'</a> element
* Allow the <a href="https://svgwg.org/svg2-draft/interact.html#ScriptElement">'script'</a> element anywhere
* Allow 'animation elements' to be descended from the <a href="https://svgwg.org/svg2-draft/linking.html#ViewElement">'view'</a> element
* Allow the 'pathLength' attribute on all <a href="https://svgwg.org/svg2-draft/shapes.html#TermBasicShapeElement">'basic shapes'</a>
* Add <a href="https://svgwg.org/svg2-draft/text.html#TextDecorationFillProperty">'text-decoration-fill'</a> and <a href="https://svgwg.org/svg2-draft/text.html#TextDecorationStrokeProperty">'text-decoration-stroke'</a> properties
* Add left|middle|center keywords for 'refX' and 'refY' attributes
* Allow <a href="https://svgwg.org/svg2-draft/painting.html#TermPaintServerElement">'paint server elements'</a> and <a href="https://svgwg.org/svg2-draft/painting.html#MarkerElement"><a href="https://svgwg.org/svg2-draft/painting.html#Markers"><a href="https://svgwg.org/svg2-draft/painting.html#MarkerProperty">'marker'</a></a></a> elements to descend from <a href="https://svgwg.org/svg2-draft/shapes.html#TermShapeElement">'shapes'</a> and be referenced through child(n)

## Synchronise with other tech (e.g. HTML)
* Add additional attributes to the <a href="https://svgwg.org/svg2-draft/linking.html#AElement">'a'</a> element to synchronise with HTML
* Added 'tabindex' attribute
* Update requirements for ‘id’ values to harmonize with HTML
* <a href="https://svgwg.org/svg2-draft/text.html#TermWhiteSpaceCharacter">'white space character'</a> set now includes form feed (U+000C) to align with HTML and CSS
* Support <a href="https://svgwg.org/svg2-draft/text.html#WhiteSpaceProperty">'white-space'</a> property in favour of xml:space' attribute 
* Support custom data attributes on all SVG elements
* Support percentages and CSS lengths in many places
* HTML 'link' element supported and must load external style sheets
* Add 'crossorigin' attribute to the <a href="https://svgwg.org/svg2-draft/embedded.html#ImageElement">'image'</a> and <a href="https://svgwg.org/svg2-draft/interact.html#ScriptElement">'script'</a> elements
* Inclusion of HTML <a href="https://svgwg.org/svg2-draft/embedded.html#HTMLElements">'audio'</a>, <a href="https://svgwg.org/svg2-draft/embedded.html#HTMLElements">'video'</a>, <a href="https://svgwg.org/svg2-draft/embedded.html#HTMLElements">'iframe'</a>, <a href="https://svgwg.org/svg2-draft/embedded.html#HTMLElements"><a href="https://svgwg.org/svg2-draft/coords.html#TermCanvas">'canvas'</a></a>, 'source', and 'track' elements

## Promote attributes to presentation attributes
* Made many attributes <a href="https://svgwg.org/svg2-draft/styling.html#TermPresentationAttribute">'presentation attributes'</a>:
  * <a href="https://svgwg.org/svg2-draft/paths.html#DProperty">'d'</a>
  * what else?
* Convert some geometry attributes to 'geometry properties'
  Geometry properties support lengths and percentages and auto:
  * <a href="https://svgwg.org/svg2-draft/shapes.html#EllipseElement">'ellipse'</a> & <a href="https://svgwg.org/svg2-draft/shapes.html#CircleElement">'circle'</a>: cx, cy
  * <a href="https://svgwg.org/svg2-draft/shapes.html#CircleElement">'circle'</a>: <a href="https://svgwg.org/svg2-draft/geometry.html#RProperty">'r'</a>
  * <a href="https://svgwg.org/svg2-draft/shapes.html#EllipseElement">'ellipse'</a>: <a href="https://svgwg.org/svg2-draft/geometry.html#RxProperty">'rx'</a>, <a href="https://svgwg.org/svg2-draft/geometry.html#RyProperty">'ry'</a>
  * <a href="https://svgwg.org/svg2-draft/struct.html#SVGElement">'svg'</a>, <a href="https://svgwg.org/svg2-draft/shapes.html#RectElement">'rect'</a>, image, <a href="https://svgwg.org/svg2-draft/embedded.html#ForeignObjectElement">'foreignObject'</a>: <a href="https://svgwg.org/svg2-draft/geometry.html#XProperty">'x'</a>, <a href="https://svgwg.org/svg2-draft/geometry.html#YProperty">'y'</a>, <a href="https://svgwg.org/svg2-draft/geometry.html#Sizing">'width'</a>, <a href="https://svgwg.org/svg2-draft/geometry.html#Sizing">'height'</a>
* Support many properties defined by other specifications (list?)

## Other Visual changes from SVG 1.1
* inner <a href="https://svgwg.org/svg2-draft/struct.html#SVGElement">'svg'</a> elements and <a href="https://svgwg.org/svg2-draft/embedded.html#ForeignObjectElement">'foreignObject'</a> elements are no longer have <a href="https://svgwg.org/svg2-draft/render.html#OverflowAndClipProperties">'overflow'</a> hidden by default
* <a href="https://svgwg.org/svg2-draft/struct.html#SVGElement">'svg'</a> root elements and <a href="https://svgwg.org/svg2-draft/embedded.html#ForeignObjectElement">'foreignObject'</a> no longer have <a href="https://svgwg.org/svg2-draft/render.html#OverflowAndClipProperties">'overflow'</a> hidden by default
* Allow scroll bars to be shown for <a href="https://svgwg.org/svg2-draft/render.html#OverflowAndClipProperties">'overflow'</a> auto in special cases

## Removed
* Remove DTD
* Removed SVG Fonts
* Removed externalResourcesRequired attribute
* Removed baseProfile and version attributes from the <a href="https://svgwg.org/svg2-draft/struct.html#SVGElement">'svg'</a> element
* Removed requiredFeatures attribute
* Removed the ‘contentStyleType’ attribute.
* Removed xml:base
* Removed defer keyword from preservedAspectRatio
* Removed the tref element
* removed the Alternate Glyph elements (altGlyph, altGlyphItem, glyphRef)
* Removed xlink:type, xlink:role, xlink:arcrole, xlink:show, and xlink:actuate attributes
* Removed the viewTarget attribute from the view element
* Remove contentScriptType attribute

## Deprecated
* methods suspendRedraw, unsuspendRedraw, and unsuspendRedrawAll on <a href="https://svgwg.org/svg2-draft/struct.html#InterfaceSVGSVGElement">'SVGSVGElement'</a>
* rootElement attribute
* forceRedraw method on <a href="https://svgwg.org/svg2-draft/struct.html#InterfaceSVGSVGElement">'SVGSVGElement'</a>
* deselectAll method on <a href="https://svgwg.org/svg2-draft/struct.html#InterfaceSVGSVGElement">'SVGSVGElement'</a>
* xml:space
* xlink:href
* xlink:title
* selectSubString() method on <a href="https://svgwg.org/svg2-draft/text.html#InterfaceSVGTextContentElement">'SVGTextContentElement'</a> interface
* <a href="https://svgwg.org/svg2-draft/interact.html#CursorElement"><a href="https://svgwg.org/svg2-draft/interact.html#CursorProperty">'cursor'</a></a> element

## API Changes
__To do: Draw up UML diagrams to show this info graphically__
* Added "length" attribute and indexed property access to all list interfaces.
* Replace <a href="http://www.w3.org/TR/2014/WD-geometry-1-20140522/#dom-dommatrix">'SVGMatrix'</a> with DOMMatrix or DOMMatrixReadOnly
* Replace <a href="http://www.w3.org/TR/2014/WD-geometry-1-20140522/#dom-domrect">'SVGRect'</a> with DOMRect or DOMRectReadOnly
* Replace <a href="http://www.w3.org/TR/2014/WD-geometry-1-20140522/#dom-dompoint">'SVGPoint'</a> with DOMPoint or DOMPointReadOnly
* Moved members from 'SVGStylable' and 'SVGLangSpace' to <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGElement">'SVGElement'</a> and removed those interfaces
* Added <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGGraphicsElement">'SVGGraphicsElement'</a>
* Moved members from 'SVGLocatable' and 'SVGTransformable' to <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGGraphicsElement">'SVGGraphicsElement'</a> and removed those interfaces
* Added <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGGeometryElement">'SVGGeometryElement'</a> with isPointInFill and isPointInStroke methods
* Removed 'SVGExternalResourcesRequired' interface
* Removed 'SVGColor' and 'SVGICCCOlor' interfaces
* Removed getPresentationAttribute method from <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGElement">'SVGElement'</a>
* Add tabindex attribute, and focus and blur methods, to <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGElement">'SVGElement'</a>
* Add activeElement attribute to Document
* <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGElement">'SVGElement'</a> now inherits GlobalEventHandlers from HTML
* extend getBBox with an argument that controls inclusion of fill or stroke
* Remove xmlbase, xmllang, and xmlspace attributes from <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGElement">'SVGElement'</a> interface
* Remove 'SVGViewSpec' interface
* Remove getTransformToElement from <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGGraphicsElement">'SVGGraphicsElement'</a>
* Allow getCTM on outermost <a href="https://svgwg.org/svg2-draft/struct.html#SVGElement">'svg'</a> element
* Make animVal an alias for baseVal and no longer reflect animated value
* Added dataset attribute to <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGElement">'SVGElement'</a>
* Moved methods pathLength, getTotalLength, and getPointAtLength to <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGGeometryElement">'SVGGeometryElement'</a>
* Removed <a href="https://svgwg.org/svg2-draft/struct.html#InterfaceSVGElementInstance">'SVGElementInstance'</a> and 'SVGElementInstanceList' interfaces
* Removed currentView and useCurrentView properties on <a href="https://svgwg.org/svg2-draft/struct.html#InterfaceSVGSVGElement">'SVGSVGElement'</a>
* Added <a href="https://svgwg.org/svg2-draft/struct.html#InterfaceSVGUnknownElement">'SVGUnknownElement'</a>
* Removed the viewport attribute from <a href="https://svgwg.org/svg2-draft/struct.html#InterfaceSVGSVGElement">'SVGSVGElement'</a>
* <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGElement">'SVGElement'</a> has been extended to replace the core functionality from <a href="https://svgwg.org/svg2-draft/struct.html#InterfaceSVGElementInstance">'SVGElementInstance'</a>.
* <a href="https://svgwg.org/svg2-draft/struct.html#InterfaceSVGSymbolElement">'SVGSymbolElement'</a> now inherits from <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGGraphicsElement">'SVGGraphicsElement'</a>
* ShadowAnimation interface defined
* <a href="https://svgwg.org/svg2-draft/styling.html#InterfaceSVGStyleElement">'SVGStyleElement'</a> now implements LinkStyle
* Remove SVGPathSeg* interfaces
* Remove 'SVGAnimatedPathData' interface
* Remove methods on 'SVGPatElement' related to SVGPathSeg* and 'SVGAnimatedPathData'
* Moved pathLength, getTotalLength() and getPointAtLength() on to <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGGeometryElement">'SVGGeometryElement'</a> interface
* animatedPoints attribute of <a href="https://svgwg.org/svg2-draft/shapes.html#InterfaceSVGAnimatedPoints">'SVGAnimatedPoints'</a> now aliases the points attribute
* Remove 'SVGPaint' interface
* Replace 'SVG' specific events with common equivalents
* Define the <a href="https://svgwg.org/svg2-draft/struct.html#InterfaceSVGUseElementShadowRoot">'SVGUseElementShadowRoot'</a> interface as an extension of the ShadowRoot interface,
  and require it to be used for use-element shadow trees


