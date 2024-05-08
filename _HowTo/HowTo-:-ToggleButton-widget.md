
<img align="center" src="assets/logo-header.png">
 &nbsp;&nbsp;&nbsp;&nbsp; [[About|Home]] &nbsp;&nbsp;&nbsp;&nbsp; [[FAQ|Frequently-Asked-Questions]] &nbsp;&nbsp;&nbsp;&nbsp; [[User Guide|User-Guide]] &nbsp;&nbsp;&nbsp;&nbsp; <a href="https://mcorino.github.io/wxRuby3">Reference documentation<a/>

***

# wxRuby ToggleButton Widget

This wxRuby guide demonstrates how to use the [Wx::ToggleButton](https://mcorino.github.io/wxRuby3/Wx/ToggleButton.html) widget with it’s various features and functions. A
complete list of options will be included here together with code examples for your convenience.

## wxRuby ToggleButton syntax

The syntax for creating a ToggleButton widget in wxRuby is as follows:

```ruby
rb = Wx::ToggleButton.new(parent, id, label, pos, size, style, validator, name)
```

Parameter descriptions:

- **parent** : Wx::Window<br>the parent window (widget) such as a Wx::Panel.
- **id** : Integer<br>Button ID. `Wx::ID_ANY` indicates a default value.
- **label** : String<br>Optional text which appears on the widget. Empty by default.
- **pos** : Array(Integer,Integer) or [Wx::Point](https://mcorino.github.io/wxRuby3/Wx/Point.html)<br>Optional coordinates for the position of the topleft corner of the widget. Default is `Wx::DEFAULT_POSITION`.
- **size** : Array(Integer,Integer) or [Wx::Size](https://mcorino.github.io/wxRuby3/Wx/Size.html)<br>Optional dimensions of the widget. Default is `Wx::DEFAULT_SIZE`.
- **style** : Integer<br>Optional styling mask for the button (such as alignment). Default is 0.
- **validator** : [Wx::Validator](https://mcorino.github.io/wxRuby3/Wx/Validator.html)<br>Optional Window validator. Default is nil.
- **name** : String<br>Optional window name. Default is Wx::CHECK_BOX_NAME_STR.

> **Note**: As with all windows, keyword constructor alternatives for all arguments but the 'parent' argument are available. See [[here|User-Guide-:-wxRuby-Extensions#keyword-constructors]] for more information.

## ToggleButton Methods

A list of useful methods which can be used on the ToggleButton widget.

| Method                                                                                              | Description                                                                       |
|-----------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| [get_value](https://mcorino.github.io/wxRuby3/Wx/ToggleButton.html#get_value-instance_method)       | Returns a bool (`true`/`false`) to reflect the current state of the ToggleButton. |
| [set_value(bool)](https://mcorino.github.io/wxRuby3/Wx/ToggleButton.html#set_value-instance_method) | Sets the ToggleButton to the state mentioned in the parameters.                   |

## Example Code

A simple example where we create two ToggleButton widgets, and set one of them to the On state.

```ruby
require 'wx'

class MyWindow < Wx::Frame
  def initialize(title)
    super(nil, title: title)
    @panel = Wx::Panel.new(self)

    toggle1 = Wx::ToggleButton.new(@panel, label: 'Off', pos: [50, 50])
    toggle2 = Wx::ToggleButton.new(@panel, label: 'On', pos: [150, 50])

    toggle2.set_value(true)
    
    centre
  end
end

Wx::App.run do
  window = MyWindow.new("wxRuby ToggleButton Guide")
  window.show
end
```

The output, where you can see both the two ToggleButton’s in different states:

![screenshot1](assets/howto-togglebutton-widget-1.png)
