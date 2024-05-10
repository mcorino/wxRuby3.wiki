
<img align="center" src="assets/logo-header.png">
 &nbsp;&nbsp;&nbsp;&nbsp; [[About|Home]] &nbsp;&nbsp;&nbsp;&nbsp; [[FAQ|Frequently-Asked-Questions]] &nbsp;&nbsp;&nbsp;&nbsp; [[User Guide|User-Guide]] &nbsp;&nbsp;&nbsp;&nbsp; <a href="https://mcorino.github.io/wxRuby3">Reference documentation<a/>

***

# wxRuby StaticBox Widget

This wxRuby guide demonstrates how to use the [Wx::StaticBox](https://mcorino.github.io/wxRuby3/Wx/StaticBox.html) widget with it’s various styles, features and functions. A
complete list of options will be included here together with code examples for your convenience.

Unlike most widgets, the StaticBox needs to be handled a bit differently. The recommended way to use a StaticBox to group 
widgets, is to make the widgets children of the StaticBox.

This is similar to how we make widgets children of the Frame itself or the Panel in the window.

## wxRuby StaticBox syntax

The syntax for creating a StaticBox widget in wxRuby is as follows:

```ruby
sb = Wx::StaticBox.new(parent, id, pos, size, style, name)
```

Parameter descriptions:

- **parent** : Wx::Window<br>the parent window (widget) such as a Wx::Panel.
- **id** : Integer<br>Button ID. `Wx::ID_ANY` indicates a default value.
- **label** : String<br>Optional text which appears on the widget. Empty by default.
- **pos** : Array(Integer,Integer) or [Wx::Point](https://mcorino.github.io/wxRuby3/Wx/Point.html)<br>Optional coordinates for the position of the topleft corner of the widget. Default is `Wx::DEFAULT_POSITION`.
- **size** : Array(Integer,Integer) or [Wx::Size](https://mcorino.github.io/wxRuby3/Wx/Size.html)<br>Optional dimensions of the widget. Default is `Wx::DEFAULT_SIZE`.
- **style** : Integer<br>Optional styling mask for the button (such as alignment). Default is 0. There are no StaticBox-specific styles, but generic `Wx::Alignment::ALIGN_LEFT`, `Wx::Alignment::ALIGN_CENTRE_HORIZONTAL` and `Wx::Alignment::ALIGN_RIGHT` can be used here to change the position of the static box label when using WXGTK (these styles are ignored under the other platforms currently).
- **name** : String<br>Optional window name. Default is `Wx::STATIC_BOX_NAME_STR`.

> **Note**: As with all windows, keyword constructor alternatives for all arguments but the 'parent' argument are available. See [[here|User-Guide-:-wxRuby-Extensions#keyword-constructors]] for more information.

## Example Code

In the below example we have created a simple StaticBox widget, and two other basic wxRuby widgets. We then assign each 
of those widgets the StaticBox widget as the parent, hence they will appear in it.

Remember to give the StaticBox a size, otherwise the widgets will not appear.

```ruby
require 'wx'

class MyWindow < Wx::Frame
  def initialize(title)
    super(nil, title: title, size: [400, 300])
    @panel = Wx::Panel.new(self)

    box = Wx::StaticBox.new(@panel, label: 'StaticBox', size: [200, 200], pos: [20, 20])

    text = Wx::StaticText.new(box, label: 'Hello World', pos: [50, 50])
    button = Wx::Button.new(box, label: 'Press Me', pos: [50, 100])

    centre
  end
end

Wx::App.run do
  window = MyWindow.new("wxRuby StaticBox Guide")
  window.show
end
```

The output of the above code:

![screenshot1](assets/howto-staticbox-widget-1.png)
