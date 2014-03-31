#Overview
Gui objects, created by calling [[gml.create|gml#create]], are the root elements of any gui you make with gml. All common gui elements are created through these gui objects, using the gui:addXXXX methods. Guis act as containers, with all child elements contained entirely inside their bounds. Depending on the styles, they can have a border on some or all sides; these borders are excluded from the "body" of the container, and can not be overlapped by contained components.

## Members:
### Properties
<dl>
<dt> style </dt>
<dd>The [[style table|GSS]] to use on this gui. Style table can be loaded with gml.loadStyle(), by default an included default style will be used.</dd>
<dt> posX, posY, width, height </dt>
<dd>The position and dimensions of the gui, in screen coordinates.</dd>
</dl>

### Methods
<dl>
<dt>gui:run()</dt>
<dd>The function that makes it go. When you're done setting up your gui, this is the function that actually runs it. Will not return unti the gui is closed.</dd>
<dt>gui:close()</dt>
<dd>Closes the gui, cleaning up the screen and restoring term to it's state prior to running the gui. At this point gui:run will exit. Can also close the gui by pushing an event "gui_close"</dd>
<dt>gui:addHandler(event,function)</dt>
<dd>Adds an event handler. Same as calling event.listen, but the gui will call event.listen when the gui is run, and automatically call gui.ignore to remove it again when the gui closes.</dd>
<dt>gui:changeFocusTo(targetElement)</dt>
<dd>Gives focus to the passed gui element, triggering relevant events and redrawing as needed.</dd>
<dt>gui:draw()</dt>
<dd>Redraws the entire gui. Shouldn't be necessary unless you've drawn over the gui with non-gui drawing code.</dd>
<dt>gui:addLabel(x,y,width,text)</dt>
<dd>Adds a [[label|Label Objects]] to the gui with the specified properties. Returns the label object.</dd>
<dt>gui:addButton(x,y,w,height,label,onClick)</dt>
<dd>Adds a [[button|Button Objects]]. onClick is a function to be called when the button is clicked on. Returns the button object.</dd>
<dt>gui:addTextField(x,y,width)</dt>
<dd>Adds a [[textfield|Textfield Objects]], for entering text.</dd>
<dt>gui:addScrollBarV(x,y,height,maxScroll,onScroll)</dt>
<dd> Adds a [[vertical scrollbar|ScrollBar Objects]], for, y'know, scrolling.</dd>
<dt>gui:addScrollBarH(x,y,width,maxScroll,onScroll)</dt>
<dd> Adds a [[horizontal scrollbar|ScrollBar Objects]], for, y'know, scrolling.</dd>
<dt>gui:addListBox(x,y,width,height,list)</dt>
<dd> Adds a [[ListBox|ListBox Objects]], which are really quite adept at listing things, and also scrolling, thanks to their integrated scroll bar.</dd>
</dl>

## Styles
Styles specific to gui are applied using the element "gui."
At present, GUIs have no states, so there are no valid :state modifiers that will affect gui styling. The gui's assigned style table will be inherited by all components in it, unless they override with their own style table. If no styles are specified, the default style will be used. Individual style properties can also be set as values directly on the gui object, ex, "gui.fill-color=0x00ffff". Styles assigned directly this way will *not* be inherited, but affect only that element.

For more general information on styles, see the [[styles page|GSS]]


###Style Properties

|Propery|Value Type|Description|
|-------|----------|-----------|
|border| boolean | should this gui have a border|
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
|fill-color-bg|int<sup><a href="#subscript1">1</a></sup>|bg color to fill the body of the gui|
|fill-ch|char<sup><a href="#subscript2">2</a></sup>|character to fill the body of the gui|

<a name=subscript1></a><sup>1</sup>colors are 24-bit, with 8 bits each R, G, and B, and can be given as normal integers, like 0 (which would be black), or hex values, like 0xff0000 (red).

<a name=subscript2></a><sup>2</sup>Characters can be single-character strings, like "+", or hexadecimal unicode identifiers in the format "U+xxxx", ex, U+263a is a smiley face symbol.
