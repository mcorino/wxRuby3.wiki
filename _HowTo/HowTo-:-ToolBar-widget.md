
<img align="center" src="assets/logo-header.png">
 &nbsp;&nbsp;&nbsp;&nbsp; [[About|Home]] &nbsp;&nbsp;&nbsp;&nbsp; [[FAQ|Frequently-Asked-Questions]] &nbsp;&nbsp;&nbsp;&nbsp; [[User Guide|User-Guide]] &nbsp;&nbsp;&nbsp;&nbsp; <a href="https://mcorino.github.io/wxRuby3">Reference documentation<a/>

***

# wxRuby ToolBar Widget

In this tutorial we will explore how to create a simple toolbar in wxRuby. A toolbar is a useful menu-like control that 
appears on your Window with a bunch of icons which act as buttons. These icons are linked to methods, such as a Save icon 
triggering a `#save` method.

Overall the [Wx::ToolBar](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html) is an important widget, which will add a lot 
of flavor and user-friendliness to your wxRuby app.

## wxRuby ToolBar Syntax

There are two ways of creating a ToolBar in wxRuby. You can either use the [#create_tool_bar](https://mcorino.github.io/wxRuby3/Wx/Frame.html#create_tool_bar-instance_method) method on the frame or 
create the ToolBar using its [constructor](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html#initialize-instance_method).

```ruby
class Wx::ToolBar
  def initialize(parent, id, pos = Wx::DEFAULT_POSITION, size = Wx::DEFAULT_SIZE, style = Wx::TB_HORIZONTAL, name = Wx::TOOL_BAR_NAME_STR)
end
```

The first method is preferred as it helps shorten your code and looks simpler. We’ll be using this method later in our 
examples.

## wxRuby ToolBar Styles

A list of available styles for the wxRuby Toolbar widget:

| ToolBar Style      | Description                                            |
|--------------------|--------------------------------------------------------|
| Wx::TB_FLAT        | Makes the ToolBar look Flat                            |
| Wx::TB_HORIZONTAL  | Makes the layout horizontal (default)                  |
| Wx::TB_VERTICAL    | Makes the layout Vertical                              |
| Wx::TB_TEXT        | Shows Text on the Toolbar (only icons shown by default) |
| Wx::TB_NOICONS     | Disables Icons on the ToolBar                          |
| Wx::TB_HORZ_LAYOUT | Puts Icons and Text side by side, instead of vertically |
| Wx::TB_HORZ_TEXT   | A combination of the TB_HORZ_LAYOUT and TB_TEXT styles |
| Wx::TB_NO_TOOLTIPS | Disables Tooltips which appear on mouse hover         |
| Wx::TB_BOTTOM      | Aligns ToolBar at the bottom                          |
| Wx::TB_RIGHT       | Aligns ToolBar to the Right                           |                             

## wxRuby ToolBar Methods

A list of useful methods for the wxRuby ToolBar:

| Method                                                                                                                                                                                                                                                                                                                                                                | Description                                                               |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| [add_tool(toolId, label, bitmap, shortHelp='', kind=Wx::ItemKind::ITEM_NORMAL)](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html#add_tool-instance_method)<br/>[add_tool(toolId, label, bitmap, bmpDisabled, kind=Wx::ItemKind::ITEM_NORMAL, shortHelp='', longHelp='', clientData=nil)](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html#add_tool-instance_method) | Adds a Tool to the Toolbar                                                |
| [add_check_tool(toolId, label, bitmap1, bmpDisabled=Wx::NULL_BITMAP, shortHelp='', longHelp='', clientData=nil)](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html#add_check_tool-instance_method)                                                                                                                                                                    | Adds a Check Tool to the ToolBar                                          |
| [add_control(control, label='')](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html#add_control-instance_method)                                                                                                                                                                                                                                                       | Adds as a Tool a widget which inherits from wx.Control (e.g: ComboBox)    |
| [add_radio_tool(toolId, label, bitmap1, bmpDisabled=Wx::NULL_BITMAP, shortHelp='', longHelp='', clientData=nil)](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html#add_radio_tool-instance_method)                                                                                                                                                                    | Adds a Radio Tool to the ToolBar                                          |
| [add_separator](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html#add_separator-instance_method)                                                                                                                                                                                                                                                                      | Adds a Separator to the ToolBar (for grouping of tools)                   |
| [clear_tools](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html#clear_tools-instance_method)                                                                                                                                                                                                                                                                          | Deletes all Tools in the ToolBar                                          |
| [delete_tool(toolid)](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html#delete_tool-instance_method)                                                                                                                                                                                                                                                                  | Deletes the Tool completely                                               |
| [enable_tool(toolid, enable)](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html#enable_tool-instance_method)                                                                                                                                                                                                                                                          | Used to Enable/Disable the Tool                                           |
| [insert_tool(pos, toolId, label, bitmap1, bmpDisabled=Wx::NULL_BITMAP, shortHelp='', longHelp='', clientData=nil)](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html#insert_tool-instance_method)                                                                                                                                                                     | Inserts a tool at the specified index position in the Toolbar             |
| [insert_control(pos, control, label='')](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html#insert_control-instance_method)                                                                                                                                                                                                                                            | Inserts a Control tool at the specified index position in the Toolbar     |
| [insert_separator(pos)](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html#insert_separator-instance_method)                                                                                                                                                                                                                                                           | Inserts a separator at the specified index position in the Toolbar        |
| [realize](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html#realize-instance_method)                                                                                                                                                                                                                                                                                  | Must be called after you have added tools into the Toolbar                |
| [remove_tool](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html#remove_tool-instance_method)                                                                                                                                                                                                                                                                          | Removes the Tool from the ToolBar, but doesn’t delete it (can be re-used) |
| [toggle_tool(toolid, toggle)](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html#toggle_tool-instance_method)                                                                                                                                                                                                                                                          | Toggles the Tool On/Off                                                   |

## Example Code

A small example showing how to create a ToolBar, add in some icons and an image showing what it all looks like.

We’ve used the [#create_tool_bar](https://mcorino.github.io/wxRuby3/Wx/Frame.html#create_tool_bar-instance_method) method to create a 
Toolbar, to which we add a few "Tools". We’ve added two simple tools using the [#add_tool](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html#add_tool-instance_method) method.

```ruby
require 'wx'

class MyWindow < Wx::Frame
  def initialize(title)
    super(nil, title: title)
    @panel = Wx::Panel.new(self)

    @toolbar = create_tool_bar
 
    # Tool 1
    @toolbar.add_tool(Wx::ID_ANY, 'Open', Wx::Bitmap(:open))
 
    # Tool 2
    @toolbar.add_tool(Wx::ID_ANY, 'Save', Wx::Bitmap(:save))

    @toolbar.realize
    
    centre
  end
end

Wx::App.run do
  window = MyWindow.new("wxRuby ToolBar Guide")
  window.show
end
```

The output of the above code:

![screenshot1](assets/howto-toolbar-widget-1.png)

> **Note**: To run this example you will need the bitmap files too. Download those [here](assets/open.xpm) and [here](assets/save.xpm). 

## Adding Check Tools

In this example we will add a Check tool in our ToolBar.

The [#add_check_tool](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html#add_check_tool-instance_method) method is used the same way as 
[#add_tool](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html#add_tool-instance_method), but it adds some extra functionality. The Tool 
that is created behaves like a [Wx::ToggleButton](https://mcorino.github.io/wxRuby3/Wx/ToggleButton.html). When you click it once, it will 
be highlighted with a blue color and turn "on". Clicking it again will turn it off.

Remember to call the [#realize](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html#realize-instance_method) method in the end, otherwise the 
tools will not show up on the ToolBar.

```ruby
require 'wx'

class MyWindow < Wx::Frame
  def initialize(title)
    super(nil, title: title)
    @panel = Wx::Panel.new(self)

    @toolbar = create_tool_bar
 
    # Tool 1
    @toolbar.add_tool(Wx::ID_ANY, 'Open', Wx::Bitmap(:open))
 
    # Tool 2
    @toolbar.add_tool(Wx::ID_ANY, 'Save', Wx::Bitmap(:save))

    # Tool 3
    @toolbar.add_check_tool(Wx::ID_ANY, 'Center', Wx::Bitmap(:center))
    
    @toolbar.realize
    
    centre
  end
end

Wx::App.run do
  window = MyWindow.new("wxRuby ToolBar Guide")
  window.show
end
```

The output, where we have selected the Center tool option:

![screenshot2](assets/howto-toolbar-widget-2.png)

> **Note**: To run this example you will need the bitmap files too. Download those [here](assets/open.xpm), [here](assets/save.xpm) and [here](assets/center.xpm). 

## Adding Control Tools

In this example we will add a Control tool in our ToolBar.

The control widget must first be created (such as a [Wx::ComboBox](https://mcorino.github.io/wxRuby3/Wx/ComboBox.html)), and parented to 
the Toolbar. It can then be added to the ToolBar using the [#add_cControl](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html#add_control-instance_method) method.

```ruby
require 'wx'

class MyWindow < Wx::Frame
  def initialize(title)
    super(nil, title: title)
    @panel = Wx::Panel.new(self)

    @toolbar = create_tool_bar
 
    # Tool 1
    @toolbar.add_tool(Wx::ID_ANY, 'Open', Wx::Bitmap(:open))
 
    # Tool 2
    @toolbar.add_tool(Wx::ID_ANY, 'Save', Wx::Bitmap(:save))

    # Tool 3
    @toolbar.add_check_tool(Wx::ID_ANY, 'Center', Wx::Bitmap(:center))

    # Tool 4
    combo = Wx::ComboBox.new(@toolbar, choices: %w[Option1 Option2])
    @toolbar.add_control(combo)
    
    @toolbar.realize
    
    centre
  end
end

Wx::App.run do
  window = MyWindow.new("wxRuby ToolBar Guide")
  window.show
end
```

The output of the above code:

![screenshot3](assets/howto-toolbar-widget-3.png)

> **Note**: To run this example you will need the bitmap files too. Download those [here](assets/open.xpm), [here](assets/save.xpm) and [here](assets/center.xpm). 
