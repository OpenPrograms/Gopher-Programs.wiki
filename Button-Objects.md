#Overview
Button objects can only be created after you have a [[gui object|GUI Objects]], by calling the gui's [[addButton|GUI Objects#addButton]] method. They are slightly more interesting than labels, being able not only to say things, but, upon being clicked, or having enter pressed when selected, causing things to happen. What kind of things? Whatever things the function you tell it to call does. The limit is your imagination!

## Members:
### Properties
<dl>
<dt> posX, posY, width, height </dt>
<dd>The position and dimensions of the button, in screen coordinates.</dd>
<dt> text </dt>
<dd> The text of the button. What it says, basically.</dd>
<dt> onClick</dt>
<dd> A function that will be called when the button is activated, by clicking or by pressing "enter" when it has focus.</dd>
<dt> style </dt>
<dd>The [[style table|Styles]] to use on this button. By default, inherits the style of it's parent gui object.</dd>
<dt> gui </dt>
<dd> the gui object this Button is contained by. </dd>
</dl>

### Methods
<dl>
<dt>button:hide()</dt>
<dd>Hides the button, preventing it from saying it's thing or being clicked and caused to do it's thing.</dd>
<dt>button:show()</dt>
<dd>Unhides, or shows, the button, allowing it to once again say it's thing and be clicked to do it's thing. </dd>
<dt>button:draw()</dt>
<dd>Forces the button to be redrawn immediately. Useful if you've been directly manipulating it's style or properties from code and need those changes to update.</dd>
</dl>



### Handlers
Handlers are properties that can be set to functions that will be called when certain events happen. Some handlers are common to all components, like onClick, while others are specific to certain types, like onScroll. However, some common handlers are implemented internally, and overriding them can cause undesired results. Only those events listed on these pages for a given element type should be assigned in your programs.
<dl>
<dt>onClick(button,mouseX,mouseY,button)</dt>
<dd>Called whenever the button is clicked on.</dd>
<dt>onDoubleClick(button,mouseX,mouseY,button)</dt>
<dd>Called when you double-click on the button. </dd>
<dt>onBeginDrag(button,mouseX,mouseY,button)</dt>
<dd>Called when the player begins to drag after clicking and holding on a button. Always follows an onBeginDrag, many of these can be received, and then a final onDrop event will be received when the user released the button. This function can optionally return a [[drag proxy|Drag and Drop Features]], an object which will be held on to by the gui and send the remaining onDrag and onDrop events. </dd>
<dt>onDrag(button,mouseX,mouseY)</dt>
<dd>called when the player drags after clicking on a button. Always follows an onBeginDrag, many of these can be received, and then a final onDrop event will be received.</dd>
<dt>onDrop(button,mouseX,mouseY,dropOver)</dt>
<dd>Called when the player releases the mouse button after dragging a button. The dropOver argument is the gui element the mouse was over when the drop occurred. </dd>
</dl>

## Styles
Styles specific to buttons are applied in [[gui style sheets|GSS]] using the selector "button". Buttons are focusable, so they can be affected styles with the :focus state.

Buttons will inherit the style table used by their containing gui, unless they are explicitly given their own style table. Individual style properties can also be set as values directly on the Button object, ex, "button.text-color=0x00ffff" would make the button's label text bright cyan. 

For more general information on styles, see the [[styles page|Styles]]

###Style Properties

|Propery|Value Type|Description|
|-------|----------|-----------|
|border| boolean | should this button have a border|
|border-top|boolean|is there a border on the top edge?|
|border-buttom|boolean|bottom...|
|border-left| boolean|no other border properties have any|
|border-right|boolean|effect unless "border" is true|
|border-color-fg| int<sup><a href="#subscript1">1</a></sup>| the fg color of characters in the border|
|border-color-bg|int<sup><a href="#subscript1">1</a></sup>|the bg color used for the border|
|border-ch-top|char<sup><a href="#subscript2">2</a></sup>|the character or unicode hex value used for top border|
|border-ch-bottom|char<sup><a href="#subscript2">2</a></sup>| character used for the bottom border|
|border-ch-left|char<sup><a href="#subscript2">2</a></sup>|character used to draw the left border|
|border-ch-right|char<sup><a href="#subscript2">2</a></sup>|character used to draw the right border|
|border-ch-corner-topleft|char<sup><a href="#subscript2">2</a></sup>|character used to draw the top-left corner|
|border-ch-corner-bottomleft|char<sup><a href="#subscript2">2</a></sup>|character used to draw the bottom-left corner|
|border-ch-corner-topright|char<sup><a href="#subscript2">2</a></sup>|character used to draw the top-right corner|
|border-ch-corner-bottomright|char<sup><a href="#subscript2">2</a></sup>|character used to draw the bottom-right corner|
|fill-color-fg|int<sup><a href="#subscript1">1</a></sup>|fg color of the char filling the body of the window|
|fill-color-bg|int<sup><a href="#subscript1">1</a></sup>|bg color to fill the body of the button|
|fill-ch|char<sup><a href="#subscript2">2</a></sup>|character to fill the body of the button|
|text-color|int<sup><a href="#subscript1">1</a></sup>|color used for the button's label|
|text-background|int<sup><a href="#subscript1">1</a></sup>|background color used for button's label|

<a name=subscript1></a><sup>1</sup>colors are 24-bit, with 8 bits each R, G, and B, and can be given as normal integers, like 0 (which would be black), or hex values, like 0xff0000 (red).

<a name=subscript2></a><sup>2</sup>Characters can be single-character strings, like "+", or hexadecimal unicode identifiers in the format "U+xxxx", ex, U+263a is a smiley face symbol.
