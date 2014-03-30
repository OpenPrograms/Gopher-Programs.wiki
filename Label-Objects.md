#Overview
Label objects can only be created after you have a [[gui object|GUI Objects]], by calling the gui's [[addLabel|GUI Objects#addLabel]] method. They are the most boring of all elements, capable of doing nothing but sitting there, saying stuff.

## Members:
### Properties
<dl>
<dt> posX, posY, width, height </dt>
<dd>The position and dimensions of the label, with position in it's gui's coordinates.</dd>
<dt> text </dt>
<dd> The text of the label. What it says, basically.</dd>
<dt> style </dt>
<dd>The [[style table|Styles]] to use on this label. If unset, inherits from it's parent gui.</dd>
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

### Handlers
Handlers are properties that can be set to functions that will be called when certain events happen. Some handlers are common to all components, like onClick, while others are specific to certain types, like onScroll. However, some common handlers are implemented internally, and overriding them can cause undesired results. Only those events listed on these pages for a given element type should be assigned in your programs.
<dl>
<dt>onClick(label,mouseX,mouseY,button)</dt>
<dd>Called whenever the label is clicked on.</dd>
<dt>onDoubleClick(label,mouseX,mouseY,button)</dt>
<dd>Called when you double-click on the label. </dd>
<dt>onBeginDrag(label,mouseX,mouseY,button)</dt>
<dd>Called when the player begins to drag after clicking and holding on a label. Always follows an onBeginDrag, many of these can be received, and then a final onDrop event will be received when the user released the button. This function can optionally return a [[drag proxy|Drag and Drop Features]], an object which will be held by the gui and send the remaining onDrag and onDrop events, </dd>
<dt>onDrag(label,mouseX,mouseY)</dt>
<dd>called when the player drags after clicking on a label. Always follows an onBeginDrag, many of these can be received, and then a final onDrop event will be received.</dd>
<dt>onDrop(label,mouseX,mouseY,dropOver)</dt>
<dd>Called when the player releases the mouse button after dragging a label. The dropOver argument is the gui element the mouse was over when the drop occurred. </dd>
</dl>

## Styles
Styles specific to labels are applied in [[gui style sheets|GSS]] using the element "label". At present, Labels have no states, so there are no valid gss :state modifiers that will affect gui styling. 

The labels' will inherit the style table used by their containing gui, unless they are explicitly given their own style table. Individual style properties can also be set as values directly on the label object, ex, "label.text-color=0x00ffff" would make the label text bright cyan. 

For more general information on styles, see the [[styles page|Styles]]

###Style Properties

|Propery|Value Type|Description|
|-------|----------|-----------|
|text-color|int<sup><a href="#subscript1">1</a></sup>|the color of the label's text|
|text-background|int<sup><a href="#subscript1">1</a></sup>|the background color used for the label|

<a name=subscript1></a><sup>1</sup>colors are 24-bit, with 8 bits each R, G, and B, and can be given as normal integers, like 0 (which would be black), or hex values, like 0xff0000 (red).
