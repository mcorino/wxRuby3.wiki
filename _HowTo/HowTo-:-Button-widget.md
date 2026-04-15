
<img align="center" src="assets/logo-header.png">
 &nbsp;&nbsp;&nbsp;&nbsp; [[About|Home]] &nbsp;&nbsp;&nbsp;&nbsp; [[FAQ|Frequently-Asked-Questions]] &nbsp;&nbsp;&nbsp;&nbsp; [[User Guide|User-Guide]] &nbsp;&nbsp;&nbsp;&nbsp; <a href="https://mcorino.github.io/wxRuby3">Reference documentation</a>

***

# wxRuby Button Widget

This wxRuby guide demonstrates how to use the [Wx::Button](https://mcorino.github.io/wxRuby3/Wx/Button.html) widget with it’s various styles, features and functions. A 
complete list of options will be included here together with code examples for your convenience.

## wxRuby Button syntax

The syntax for creating a Button widget in wxRuby is as follows:

```ruby
myButton = Wx::Button.new(parent, id, label, pos, size, style, validator, name)
```

Parameter descriptions:

- **parent** : Wx::Window<br>the parent window (widget) such as a Wx::Panel.
- **id** : Integer<br>Button ID. `Wx::ID_ANY` indicates a default value.
- **label** : String<br>Optional text which appears on the button. Empty by default.
- **pos** : Array(Integer,Integer) or [Wx::Point](https://mcorino.github.io/wxRuby3/Wx/Point.html)<br>Optional coordinates for the position of the topleft corner of the button. Default is `Wx::DEFAULT_POSITION`.
- **size** : Array(Integer,Integer) or [Wx::Size](https://mcorino.github.io/wxRuby3/Wx/Size.html)<br>Optional dimensions of the button. Default is `Wx::DEFAULT_SIZE`.
- **style** : Integer<br>Optional styling mask for the button (such as alignment). Default is 0. 
- **validator** : [Wx::Validator](https://mcorino.github.io/wxRuby3/Wx/Validator.html)<br>Optional Window validator. Default is nil.
- **name** : String<br>Optional window name. Default is Wx::BUTTON_NAME_STR.

> **Note**: As with all windows, keyword constructor alternatives for all arguments but the 'parent' argument are available. See [[here|User-Guide-:-wxRuby-Extensions#keyword-constructors]] for more information. 

## Button Styles

Available styles for the Button widget:

| Button Style      | Description                                                                                |
|-------------------|--------------------------------------------------------------------------------------------|
| Wx::BU_LEFT       | Aligns the Label to the left. WXMSW and WxGTK only.                                        |
| Wx::BU_TOP        | Aligns the Label to the top. WXMSW and WxGTK only.                                         |
| Wx::BU_RIGHT      | Aligns the Label to the right. WXMSW and WxGTK only.                                       |
| Wx::BU_BOTTOM     | Aligns the Label to the bottom. WXMSW and WxGTK only.                                      |
| Wx::BU_EXACTFIT   | Overrides the Default settings, and ensures button is just big enough to fit the contents. |
| Wx::BU_NOTEXT     | Disables the display of the text label in the button even if it has one.                   |
| Wx::BORDER_NONE   | Creates a button without border.                                                           |

> **Note**: Some of these Styles are not available on certain platforms.

## Example Code

In the example below, we have created a simple Button Widget in our wxRuby Window.

```ruby
require 'wx'

class MyFrame < Wx::Frame
  def initialize(title)
    super(nil, title: title)
    panel = Wx::Panel.new(self)

    close_btn = Wx::Button.new(panel, label: 'Close', pos: [50,50], size: [100,30])
    evt_button close_btn, :close_window

    centre 
  end
    
  def close_window(_evt)
    close
  end
end

Wx::App.run { MyFrame.new('wxRuby Button Guide').show }
```

A few interesting things to note:

1. the keyword constructor alternative is used
1. the `id` argument is not specified (this will cause it to use it’s default value)
1. the `size` argument specifies to create a button 100 pixels wide, and 30 pixels tall.
1. the `pos` argument specifies to place the button at coordinates [x=50, y=50] of the window. This coordinate will be the topleft corner of the button.
1. the named event connector for buttons, [Wx::EvtHandler#evt_button](https://mcorino.github.io/wxRuby3/Wx/EvtHandler.html#evt_button-instance_method), is used to connect the `close_window` method we defined. (This makes sure that whenever the `Wx::EVT_BUTTON` event is detected to call the specified handler method).

Output of the above code:

![screenshot1](assets/howto-button-widget-1.png)

## Displaying Images on Button widget

The Button widget comes with a built in feature that allows you to set a [Wx::Bitmap](https://mcorino.github.io/wxRuby3/Wx/Bitmap.html) image for the button, effectively making 
it an image Button.

First we need to create a Bitmap object using the filepath to a valid image.

```ruby
close_icon = Wx::Bitmap.new("delete.xpm")
```

Next we just need to use the [Wx::Button#set_bitmap](https://mcorino.github.io/wxRuby3/Wx/Button.html#set_bitmap-instace_method) method, 
which takes the [Wx::Bitmap](https://mcorino.github.io/wxRuby3/Wx/Bitmap.html) that we created earlier as an argument.

```ruby
close_btn = Wx::Button.new(panel, pos: [50,50], label: 'Close')
evt_button close_btn, :close_window
close_btn.set_bitmap(close_icon)
```

The Complete Example Code:

```ruby
require 'wx'

class MyFrame < Wx::Frame
  def initialize(title)
    super(nil, title: title)
    panel = Wx::Panel.new(self)

    close_icon = Wx::Bitmap.new("delete.xpm")
    
    close_btn = Wx::Button.new(panel, label: 'Close', pos: [50,50], size: [100,30])
    evt_button close_btn, :close_window
    close_btn.set_bitmap(close_icon)

    centre 
  end
    
  def close_window(_evt)
    close
  end
end

Wx::App.run { MyFrame.new('wxRuby Button Guide').show }
```

> **Note**: To run this example you will need the icon file too. Download that [here](assets/delete.xpm).

Output:

![screenshot2](assets/howto-button-widget-2.png)

This marks the end of the wxRuby Button widget guide.  
