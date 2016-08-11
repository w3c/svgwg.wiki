_Do not edit this page directly. Instead, see https://github.com/nikosandronikos/svg2-info_

***

_I'd like to move this into a proper matrix where we can list implementer feedback and support, but for now here's a basic list of what is new in SVG 2._

_Note: this list is now mostly complete, but is still being tidied up_

This list:
* Tries to describe new features and new behaviours
* Does not list features moved from one SVG spec to another (e.g. SVG Tiny 1.2 to SVG 2, SVG 1.1 to CSS Masking Level 1)

## Key new features:

### New elements: 

- <a href="https://svgwg.org/svg2-draft/pservers.html#MeshGradientElement">'meshgradient'</a>, <a href="https://svgwg.org/svg2-draft/pservers.html#MeshrowElement">'meshrow'</a> and <a href="https://svgwg.org/svg2-draft/pservers.html#MeshpatchElement">'meshpatch'</a> define gradient mesh paint servers to define two-dimensional gradients with arbitrary shapes; <a href="https://svgwg.org/svg2-draft/shapes.html#MeshElement">'mesh'</a> draws a path-like shape that tightly fits a mesh gradient and is filled with it
- <a href="https://svgwg.org/svg2-draft/pservers.html#HatchElement">'hatch'</a> and <a href="https://svgwg.org/svg2-draft/pservers.html#HatchpathElement">'hatchpath'</a> define a hatch paint server, which draws a repeating pattern of paths that are continuous in one dimension and tiled in the other
- Selected HTML embedded content elements (<a href="https://svgwg.org/svg2-draft/embedded.html#HTMLElements">'video'</a>, <a href="https://svgwg.org/svg2-draft/embedded.html#HTMLElements">'audio'</a>, <a href="https://svgwg.org/svg2-draft/embedded.html#HTMLElements"><a href="https://svgwg.org/svg2-draft/coords.html#TermCanvas">'canvas'</a></a>, <a href="https://svgwg.org/svg2-draft/embedded.html#HTMLElements">'iframe'</a>) can now be embedded direcly in SVG without requiring a <a href="https://svgwg.org/svg2-draft/embedded.html#ForeignObjectElement">'foreignObject'</a> wrapper
- Selected HTML metadata elements ('base', 'link', 'meta', <a href="https://svgwg.org/svg2-draft/styling.html#StyleElement">'style'</a>, and <a href="https://svgwg.org/svg2-draft/interact.html#ScriptElement">'script'</a>) can be included within the SVG fragment and have their normal effect (but except for linked stylesheets, user agents are only required to support them if they already support HTML)

### New attributes on existing elements:
* 'tabindex' on all rendered elements
* 'role' and WAI-ARIA state & property attributes on all elements
* 'href' as a replacement for 'xlink:href'
* 'lang' as a replacement for 'xml:lang'
* 'fr' on the <a href="https://svgwg.org/svg2-draft/pservers.html#RadialGradientElement">'radialGradient'</a> element allows control of the radius of focal circle
* 'refX' and 'refY' on a <a href="https://svgwg.org/svg2-draft/struct.html#SymbolElement">'symbol'</a> element supports more precise placement in maps and data charts
* <a href="https://svgwg.org/svg2-draft/geometry.html#XProperty">'x'</a>,<a href="https://svgwg.org/svg2-draft/geometry.html#YProperty">'y'</a>,<a href="https://svgwg.org/svg2-draft/geometry.html#Sizing">'width'</a>, and <a href="https://svgwg.org/svg2-draft/geometry.html#Sizing">'height'</a> on a symbol (as presentation attributes)
* 'pathLength' attribute on all <a href="https://svgwg.org/svg2-draft/shapes.html#TermBasicShapeElement">'basic shapes'</a>

### New style properties:
* Support <a href="https://svgwg.org/svg2-draft/render.html#ZIndexProperty">'z-index'</a> on all SVG elements and define how SVG creates <a href="https://svgwg.org/svg2-draft/render.html#TermStackingContext">'stacking contexts'</a>
* <a href="https://svgwg.org/svg2-draft/painting.html#PaintOrderProperty">'paint-order'</a> property to control stroke, fill, and marker drawing order.
  Has implementations in Firefox, WebKit, Blink, and Inkscape.
* <a href="https://svgwg.org/svg2-draft/coords.html#VectorEffectProperty">'vector-effect'</a> property with non-scaling-size, non-rotation, and fixed-position as options (in addition to non-scaling-stroke which was defined in SVG Tiny 1.2)
* Many properties to control text layout (see section on text changes, below)
* Support now required for these CSS properties defined elsewhere (in addition to styles that were required in SVG 1.1):
  * <a href="https://svgwg.org/svg2-draft/text.html#TextOverflowProperty">'text-overflow'</a>, 
  * 'isolation', 'mix-blend-mode', 
  * <a href="https://svgwg.org/svg2-draft/coords.html#TransformProperty">'transform'</a>, <a href="https://drafts.csswg.org/css-transforms/#transform-origin-property">'transform-origin'</a>, <a href="https://drafts.csswg.org/css-transforms/#transform-box">'transform-box'</a>, 
  * <a href="http://www.w3.org/TR/css-text-3/#text-align-property">'text-align'</a>, <a href="http://dev.w3.org/csswg/css-text/#text-align-all-property">'text-align-all'</a>, <a href="http://www.w3.org/TR/css-text-3/#text-align-last-property">'text-align-last'</a>, <a href="http://www.w3.org/TR/css-text-3/#text-indent-property">'text-indent'</a>, 
  * <a href="https://svgwg.org/svg2-draft/text.html#WhiteSpaceProperty">'white-space'</a>, <a href="https://www.w3.org/TR/css-text-4/#propdef-text-space-collapse">'text-space-collapse'</a>
  * <a href="https://drafts.csswg.org/css-inline/#transverse-alignment">'vertical-align'</a>
  * <a href="http://www.w3.org/TR/css-fonts-3/#font-feature-settings-prop">'font-feature-settings'</a>, <a href="http://www.w3.org/TR/css-fonts-3/#font-kerning-prop">'font-kerning'</a>, <a href="http://www.w3.org/TR/css-fonts-3/#font-size-adjust-prop">'font-size-adjust'</a>, new <a href="https://svgwg.org/svg2-draft/text.html#FontVariantProperty">'font-variant'</a> sub-properties
  * New <a href="https://svgwg.org/svg2-draft/text.html#TextDecorationProperties">'text-decoration'</a> sub-properties
* <a href="https://svgwg.org/svg2-draft/text.html#TextDecorationFillProperty">'text-decoration-fill'</a> and <a href="https://svgwg.org/svg2-draft/text.html#TextDecorationStrokeProperty">'text-decoration-stroke'</a> properties defined to complement the new <a href="https://svgwg.org/svg2-draft/text.html#TextDecorationProperties">'text-decoration'</a> sub-properties

### Geometric attributes that can now be specified as style properties:
* <a href="https://svgwg.org/svg2-draft/geometry.html#XProperty">'x'</a>, <a href="https://svgwg.org/svg2-draft/geometry.html#YProperty">'y'</a>, <a href="https://svgwg.org/svg2-draft/geometry.html#Sizing">'width'</a> and <a href="https://svgwg.org/svg2-draft/geometry.html#Sizing">'height'</a> on <a href="https://svgwg.org/svg2-draft/struct.html#SVGElement">'svg'</a>, <a href="https://svgwg.org/svg2-draft/shapes.html#RectElement">'rect'</a>, image, <a href="https://svgwg.org/svg2-draft/embedded.html#ForeignObjectElement">'foreignObject'</a>, <a href="https://svgwg.org/svg2-draft/struct.html#UseElement">'use'</a>, and <a href="https://svgwg.org/svg2-draft/struct.html#SymbolElement">'symbol'</a>
* <a href="https://svgwg.org/svg2-draft/geometry.html#CxProperty">'cx'</a> and <a href="https://svgwg.org/svg2-draft/geometry.html#CyProperty">'cy'</a> on <a href="https://svgwg.org/svg2-draft/shapes.html#EllipseElement">'ellipse'</a> & <a href="https://svgwg.org/svg2-draft/shapes.html#CircleElement">'circle'</a>
* <a href="https://svgwg.org/svg2-draft/geometry.html#RProperty">'r'</a> on <a href="https://svgwg.org/svg2-draft/shapes.html#CircleElement">'circle'</a>
* <a href="https://svgwg.org/svg2-draft/geometry.html#RxProperty">'rx'</a> and <a href="https://svgwg.org/svg2-draft/geometry.html#RyProperty">'ry'</a> on <a href="https://svgwg.org/svg2-draft/shapes.html#EllipseElement">'ellipse'</a> & <a href="https://svgwg.org/svg2-draft/shapes.html#RectElement">'rect'</a>
* <a href="https://svgwg.org/svg2-draft/paths.html#DProperty">'d'</a> on a <a href="https://svgwg.org/svg2-draft/paths.html#PathElement">'path'</a>

### New values for existing properties or attributes:
* 'context-fill' and 'context-stroke' values for <a href="https://svgwg.org/svg2-draft/painting.html#TermFill"><a href="https://svgwg.org/svg2-draft/painting.html#FillProperty">'fill'</a></a> and <a href="https://svgwg.org/svg2-draft/painting.html#TermStroke"><a href="https://svgwg.org/svg2-draft/painting.html#StrokeProperty">'stroke'</a></a>.
  These allow, for example, <a href="https://svgwg.org/svg2-draft/painting.html#MarkerElement"><a href="https://svgwg.org/svg2-draft/painting.html#Markers"><a href="https://svgwg.org/svg2-draft/painting.html#MarkerProperty">'marker'</a></a></a> elements to match the stroke paint of the path they are marking.
* 'child' and `child(_n_)` referencences instead of `url()` references for paint servers and markers.
* New value 'auto-start-reverse' for the 'orient' attribute of the <a href="https://svgwg.org/svg2-draft/painting.html#MarkerElement"><a href="https://svgwg.org/svg2-draft/painting.html#Markers"><a href="https://svgwg.org/svg2-draft/painting.html#MarkerProperty">'marker'</a></a></a> element.  This allows the same arrow marker to be used at the start and end of a line, automatically transformed to point in opposite directions.
  Has implementations in Firefox, WebKit, Blink, and Inkscape.
* New values 'miter-clip' and 'arcs' for <a href="https://svgwg.org/svg2-draft/painting.html#StrokeLinejoinProperty">'stroke-linejoin'</a> provide more aesthetically pleasing <a href="https://svgwg.org/svg2-draft/painting.html#TermLineJoinShape">'line join shape'</a>
* 'auto' values for <a href="https://svgwg.org/svg2-draft/geometry.html#RxProperty">'rx'</a> and <a href="https://svgwg.org/svg2-draft/geometry.html#RyProperty">'ry'</a>
* Add left|middle|center keywords for 'refX' and 'refY' attributes

### New interfaces:
* <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGGraphicsElement">'SVGGraphicsElement'</a> interface merges various previous interfaces
* <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGGeometryElement">'SVGGeometryElement'</a> defines common behavior for all shapes
* <a href="https://svgwg.org/svg2-draft/struct.html#InterfaceSVGUnknownElement">'SVGUnknownElement'</a> is used for unrecognized markup in the SVG namespace
* <a href="https://svgwg.org/svg2-draft/struct.html#InterfaceSVGUseElementShadowRoot">'SVGUseElementShadowRoot'</a> interface as an extension of the ShadowRoot interface,
  and require it to be used for use-element shadow trees
* <a href="https://svgwg.org/svg2-draft/struct.html#InterfaceShadowAnimation">'ShadowAnimation'</a> interface defines a read-only clone of a WAAPI animation for use-element shadow trees

### New/expanded interface methods and properties:
(See also other API changes, below)

* Added "length" attribute and indexed property access to all list interfaces.
* Extend getBBox() method of <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGGraphicsElement">'SVGGraphicsElement'</a> with an argument that controls inclusion of the fill or the stroke
* isPointInFill and isPointInStroke methods added for all shapes (<a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGGeometryElement">'SVGGeometryElement'</a>)
* getTotalLength and getPointAtLength methods now available for all shapes (<a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGGeometryElement">'SVGGeometryElement'</a>)
* focus and blur methods, on any <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGElement">'SVGElement'</a>

### New path features:
* Allow closepath commands 'Z' and 'z' to fill in missing <a href="https://svgwg.org/svg2-draft/paths.html#PathData">'path data'</a> from previous commands
* Added bearing path commands 'B' and 'b' to <a href="https://svgwg.org/svg2-draft/paths.html#PathData">'path data'</a>
* Define a canonical equivalent path for all basic shapes (used in stroke dashing and marker positioning)


## Text changes
* CSS based multi-line text for <a href="https://svgwg.org/svg2-draft/text.html#TermTextContentElement">'text content elements'</a>:
  1. text area is contrained using <a href="https://svgwg.org/svg2-draft/text.html#InlineSizeProperty">'inline-size'</a>
  2. SVG creates a <a href="https://svgwg.org/svg2-draft/text.html#TermContentArea">'content area'</a> and defers to CSS to perform layout within that area
* Support more whitespace preservation options, using CSS <a href="https://svgwg.org/svg2-draft/text.html#WhiteSpaceProperty">'white-space'</a> property
* Support text in a shape using the <a href="https://svgwg.org/svg2-draft/text.html#TextShapeInside">'shape-inside'</a> and <a href="https://svgwg.org/svg2-draft/text.html#TextShapeSubtract">'shape-subtract'</a> properties, modified by the <a href="https://svgwg.org/svg2-draft/text.html#TextShapeImageThreshold">'shape-image-threshold'</a>, <a href="https://svgwg.org/svg2-draft/text.html#TextShapePadding">'shape-padding'</a> and <a href="https://svgwg.org/svg2-draft/text.html#TextShapeMargin">'shape-margin'</a> properties
* Text on a path changes:
    * allow <a href="https://svgwg.org/svg2-draft/text.html#TextPathElement">'textPath'</a> element to directly specify path data through the path attribute
    * Allow referencing basic shapes from <a href="https://svgwg.org/svg2-draft/text.html#TextPathElement">'textPath'</a> element
    * Add 'side' attribute to <a href="https://svgwg.org/svg2-draft/text.html#TextPathElement">'textPath'</a> to enable control of which side of the path text is placed on
    * Clarify other areas where there have been inconsistencies
* Require CSS/OpenType font feature support (alternative glyphs, <a href="https://svgwg.org/svg2-draft/text.html#FontVariantProperty">'font-variant'</a>, etc.)
* Require support for @font-face rules
* Masks, filters and other graphics effects may now be applied to <a href="https://svgwg.org/svg2-draft/text.html#TextElement">'tspan'</a> and <a href="https://svgwg.org/svg2-draft/text.html#TextPathElement">'textPath'</a> elements
* Support ::first-letter & ::first-line pseudo selectors on <a href="https://svgwg.org/svg2-draft/text.html#TextElement">'text'</a> element
* WOFF font support now required
* Vertical text and alternative text baseline properties now harmonized with CSS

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

## Interactivity Changes
* Require user agents that support <a href="https://svgwg.org/specs/integration#processing-modes">'interaction'</a> to include :focus and ::selection styles.
* Allow scroll bars when the <a href="https://svgwg.org/svg2-draft/render.html#OverflowAndClipProperties">'overflow'</a> property is set to scroll on <a href="https://svgwg.org/svg2-draft/struct.html#SVGElement">'svg'</a> elements
* 'clip' and <a href="https://svgwg.org/svg2-draft/render.html#OverflowAndClipProperties">'overflow'</a> no longer ignored when SVG document referenced via <a href="https://svgwg.org/svg2-draft/embedded.html#ImageElement">'image'</a>
* Allow <a href="https://svgwg.org/svg2-draft/coords.html#TermBoundingBox">'bounding box'</a> area to be used for <a href="https://svgwg.org/svg2-draft/interact.html#PointerEventsProperty">'pointer-events'</a> via the 'bounding-box' value
* Replace SVG-specific events with common equivalents

## Other New Behavior or Visual Changes:
* <a href="https://svgwg.org/svg2-draft/struct.html#UnknownElement">'unknown'</a> elements are treated as a <a href="https://svgwg.org/svg2-draft/struct.html#GElement">'g'</a> or <a href="https://svgwg.org/svg2-draft/text.html#TextElement">'tspan'</a> element
* Allow <a href="https://svgwg.org/svg2-draft/painting.html#TermPaintServerElement">'paint server elements'</a> and <a href="https://svgwg.org/svg2-draft/painting.html#MarkerElement"><a href="https://svgwg.org/svg2-draft/painting.html#Markers"><a href="https://svgwg.org/svg2-draft/painting.html#MarkerProperty">'marker'</a></a></a> elements to descend from <a href="https://svgwg.org/svg2-draft/shapes.html#TermShapeElement">'shapes'</a> and be referenced through child(n) instead of by ID
* Allow <a href="https://svgwg.org/svg2-draft/painting.html#Markers">'markers'</a> on all shapes
* Make the content model of many elements more flexible, e.g. the <a href="https://svgwg.org/svg2-draft/interact.html#ScriptElement">'script'</a> element is allowed anywhere; 'animation elements' can be descended from the <a href="https://svgwg.org/svg2-draft/linking.html#ViewElement">'view'</a> element
* <a href="https://svgwg.org/svg2-draft/struct.html#SVGElement">'svg'</a> elements that are children of HTML elements or <a href="https://svgwg.org/svg2-draft/embedded.html#ForeignObjectElement">'foreignObject'</a> elements no longer have <a href="https://svgwg.org/svg2-draft/render.html#OverflowAndClipProperties">'overflow'</a> hidden by default
* <a href="https://svgwg.org/svg2-draft/embedded.html#ForeignObjectElement">'foreignObject'</a> elements no longer have <a href="https://svgwg.org/svg2-draft/render.html#OverflowAndClipProperties">'overflow'</a> hidden by default
* New guidance on resolving URLs and loading external files
* Conditional processing attributes and <a href="https://svgwg.org/svg2-draft/struct.html#SwitchElement">'switch'</a> only affect the display of the relevant elements, not processing of styles, scripts, or fetching of external resources.
* Clearer guidance given on the intrinsic sizing of SVG elements when embedded in other layout systems

## Accessibility Improvements
Additional accessibility implementation requirements are defined in the [SVG Accessibility API Mappings](w3c.github.io/aria/svg-aam/svg-aam.html) specification.

* Provide both declarative ('tabindex') and scripted control over which elements receive <a href="https://svgwg.org/svg2-draft/interact.html#Focus">'keyboard focus'</a>, allowing the creation of keyboard-accessible widgets, in a manner consistent with HTML.
* Allow 'WAI-ARIA attributes' (role and also state and property attributes) on all elements.
* Define default and allowed 'role' values for each element.
* Allow alternative text metadata (<a href="https://svgwg.org/svg2-draft/struct.html#TitleElement">'title'</a> and <a href="https://svgwg.org/svg2-draft/struct.html#DescElement">'desc'</a>) to be provided in multiple language versions in the same file.

## Internationalisation Improvements
* Ordering of 'systemLanguage' preferences follows SMIL allowReorder definition, allowing language selection to better match user preferences.
* The 'lang' attribute replace 'xml:lang' for greater language support in non-XML contexts (e.g., in HTML 5) and for authoring consistency.
* Required support for the :lang() CSS pseudoclass.
* Alternative text metadata (<a href="https://svgwg.org/svg2-draft/struct.html#TitleElement">'title'</a> and <a href="https://svgwg.org/svg2-draft/struct.html#DescElement">'desc'</a>) can be provided in multiple language versions in the same file, with the user agent selecting based on system language preferences.
* Support for non-Western writing modes is now harmonized with CSS, which should lead to wider and more consistent implementations; includes support for additional vertical writing modes compared to SVG 1.1.

## Improved Harmonization with HTML
* Add additional attributes to the <a href="https://svgwg.org/svg2-draft/linking.html#AElement">'a'</a> element to synchronise with HTML
* Focus control uses the same model as HTML ('tabindex' attribute, `focus` and `blur` methods)
* Update requirements for ‘id’ values to harmonize with HTML
* Support custom data attributes on all SVG elements
* HTML 'link' element supported and must load external style sheets; other HTML metadata supported
* Add 'crossorigin' attribute to the <a href="https://svgwg.org/svg2-draft/embedded.html#ImageElement">'image'</a> and <a href="https://svgwg.org/svg2-draft/interact.html#ScriptElement">'script'</a> elements
* Inclusion of HTML <a href="https://svgwg.org/svg2-draft/embedded.html#HTMLElements">'audio'</a>, <a href="https://svgwg.org/svg2-draft/embedded.html#HTMLElements">'video'</a>, <a href="https://svgwg.org/svg2-draft/embedded.html#HTMLElements">'iframe'</a>, <a href="https://svgwg.org/svg2-draft/embedded.html#HTMLElements"><a href="https://svgwg.org/svg2-draft/coords.html#TermCanvas">'canvas'</a></a>, 'source', and 'track' elements
* Many DOM API interfaces have been harmonized (see Other API changes, below)

## Improved Harmonization with CSS
* CSS support now required for user agents
* <a href="https://svgwg.org/svg2-draft/coords.html#TransformProperty">'transform'</a> attributes and properties now defined in CSS Transforms
* Clipping and masking now defined in CSS Masking spec
* Filters now defined in CSS Filters spec
* Use CSS parsing rules for all presentation attributes and many other attributes
* Support <a href="https://svgwg.org/svg2-draft/text.html#WhiteSpaceProperty">'white-space'</a> property in favour of xml:space' attribute 
* <a href="https://svgwg.org/svg2-draft/text.html#TermWhiteSpaceCharacter">'white space character'</a> set now includes form feed (U+000C) to align with HTML and CSS
* Support percentages and CSS lengths in many places
* Elements that are never rendered are now defined in terms of user agent stylesheets
* Required support for @media, @import, @charset and @font-face
* Required support for all pseudo-classes defined in CSS 2.1
* Required support for ::first-line and ::first-letter pseudo-elements, and for ::selection in interactive user agents
* SVGStyleElement now implements the LinkStyle interface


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
* Removed contentScriptType attribute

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
* 'kerning', <a href="https://svgwg.org/svg2-draft/text.html#GlyphOrientationVerticalProperty">'glyph-orientation-vertical'</a>, <a href="https://svgwg.org/svg2-draft/text.html#GlyphOrientationHorizontalProperty">'glyph-orientation-horizontal'</a>

## Other API Changes
__To do: Draw up UML diagrams to show this info graphically__
* Replace <a href="http://www.w3.org/TR/2014/WD-geometry-1-20140522/#dom-dommatrix">'SVGMatrix'</a> with DOMMatrix or DOMMatrixReadOnly
* Replace <a href="http://www.w3.org/TR/2014/WD-geometry-1-20140522/#dom-domrect">'SVGRect'</a> with DOMRect or DOMRectReadOnly
* Replace <a href="http://www.w3.org/TR/2014/WD-geometry-1-20140522/#dom-dompoint">'SVGPoint'</a> with DOMPoint or DOMPointReadOnly
* Moved members from 'SVGStylable' and 'SVGLangSpace' to <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGElement">'SVGElement'</a> and removed those interfaces
* Moved members from 'SVGLocatable' and 'SVGTransformable' to <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGGraphicsElement">'SVGGraphicsElement'</a> and removed those interfaces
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
* Removed the viewport attribute from <a href="https://svgwg.org/svg2-draft/struct.html#InterfaceSVGSVGElement">'SVGSVGElement'</a>
* <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGElement">'SVGElement'</a> has been extended to replace the core functionality from <a href="https://svgwg.org/svg2-draft/struct.html#InterfaceSVGElementInstance">'SVGElementInstance'</a>.
* <a href="https://svgwg.org/svg2-draft/struct.html#InterfaceSVGSymbolElement">'SVGSymbolElement'</a> now inherits from <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGGraphicsElement">'SVGGraphicsElement'</a>
* ShadowAnimation interface defined
* <a href="https://svgwg.org/svg2-draft/styling.html#InterfaceSVGStyleElement">'SVGStyleElement'</a> now implements LinkStyle
* Remove SVGPathSeg* interfaces
* Remove 'SVGAnimatedPathData' interface
* Remove methods on <a href="https://svgwg.org/svg2-draft/paths.html#InterfaceSVGPathElement">'SVGPathElement'</a> related to SVGPathSeg* and 'SVGAnimatedPathData'
* Moved pathLength, getTotalLength() and getPointAtLength() on to <a href="https://svgwg.org/svg2-draft/types.html#InterfaceSVGGeometryElement">'SVGGeometryElement'</a> interface
* animatedPoints attribute of <a href="https://svgwg.org/svg2-draft/shapes.html#InterfaceSVGAnimatedPoints">'SVGAnimatedPoints'</a> now aliases the points attribute
* Remove 'SVGPaint' interface
* Replace SVG-specific events with common equivalents


