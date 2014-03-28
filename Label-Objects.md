#Overview
Label objects can only be created after you have a [[gui object|GUI Objects]], by calling the gui's [[addLabel|GUI Object#addLabel]] method. They are the most boring of all elements, capable of doing nothing but sitting there, saying stuff.

## Members:
### Properties
<dl>
<dt> posX, posY, width, height </dt>
<dd>The position and dimensions of the gui, in screen coordinates.</dd>
<dt> text </dt>
<dd> The text of the label. What it says, basically.</dd>
<dt> style </dt>
<dd>The [[style table|Styles]] to use on this gui. Style table can be loaded with gml.loadStyle(), by default an included default style will be used.</dd>
<dt> gui </dt>
<dd> the gui object this label is contained by. </dd>
</dl>

### Methods
<dl>
<dt>label:hide()</dt>
<dd>Hides the label, preventing it from saying it's thing and and making it sad.</dd>
<dt>label:show()</dt>
<dd>Unhides, or shows, the label, allowing it to say it's thing and making it happy again.</dd>
<dt>label:draw()</dt>
<dd>Forces the label to be redrawn immediately. Useful if you've been directly manipulating it's style or properties from code and need those changes to update.</dd>
</dl>

## Styles
Styles specific to labels are applied in [[gui style sheets|GSS]] using the element "label". At present, Labels have no states, so there are no valid gss :state modifiers that will affect gui styling. 

The labels' will inherit the style table used by their containing gui, unless they are explicitly given their own style table. Individual style properties can also be set as values directly on the label object, ex, "label.text-color=0x00ffff" would make the label text bright cyan. 

For more general information on styles, see the [[styles page|Styles]]

###Style Properties
***NOTE*** *gui elements do not currently support borders! But they will, as soon as I separate the border drawing code from the button methods into a common method.*

|Propery|Value Type|Description|
|-------|----------|-----------|
|text-color|int<sup><a href="#subscript1">1</a></sup>|the color of the label's text|
|text-background|int<sup><a href="#subscript1">1</a></sup>|the background color used for the label|

<a name=subscript1></a><sup>1</sup>colors are 24-bit, with 8 bits each R, G, and B, and can be given as normal integers, like 0 (which would be black), or hex values, like 0xff0000 (red).

<a name=subscript2></a><sup>2</sup>Characters can be single-character strings, like "+", or unicode character references in hexadecimal, ex, 0x263a is a smiley face symbol.
