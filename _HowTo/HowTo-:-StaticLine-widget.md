
<img align="center" src="assets/logo-header.png">
 &nbsp;&nbsp;&nbsp;&nbsp; [[About|Home]] &nbsp;&nbsp;&nbsp;&nbsp; [[FAQ|Frequently-Asked-Questions]] &nbsp;&nbsp;&nbsp;&nbsp; [[User Guide|User-Guide]] &nbsp;&nbsp;&nbsp;&nbsp; <a href="https://mcorino.github.io/wxRuby3">Reference documentation<a/>

***

# wxRuby StaticLine Widget

This wxRuby guide demonstrates how to use the [Wx::StaticLine](https://mcorino.github.io/wxRuby3/Wx/StaticLine.html) widget with it’s various styles, features and functions. A
complete list of options will be included here together with code examples for your convenience.

The StaticLine widget is a simple line that is drawn on the window. The size of this line can be manipulated through the use of parameters.

## wxRuby StaticLine syntax

The syntax for creating a RadioButton widget in wxRuby is as follows:

```ruby
rb = Wx::StaticLine.new(parent, id, pos, size, style, name)
```

Parameter descriptions:

- **parent** : Wx::Window<br>the parent window (widget) such as a Wx::Panel.
- **id** : Integer<br>Button ID. `Wx::ID_ANY` indicates a default value.
- **pos** : Array(Integer,Integer) or [Wx::Point](https://mcorino.github.io/wxRuby3/Wx/Point.html)<br>Optional coordinates for the position of the topleft corner of the widget. Default is `Wx::DEFAULT_POSITION`.
- **size** : Array(Integer,Integer) or [Wx::Size](https://mcorino.github.io/wxRuby3/Wx/Size.html)<br>Optional dimensions of the widget. Default is `Wx::DEFAULT_SIZE`.
- **style** : Integer<br>Optional styling mask for the button (such as alignment). Default is `Wx::LI_HORIZONTAL`.
- **name** : String<br>Optional window name. Default is Wx::STATIC_LINE_NAME_STR.

> **Note**: As with all windows, keyword constructor alternatives for all arguments but the 'parent' argument are available. See [[here|User-Guide-:-wxRuby-Extensions#keyword-constructors]] for more information.

## StaticLine Styles

Available styles for the StaticLine widget:

| Button Style      | Description                  |
|-------------------|------------------------------|
| Wx::LI_HORIZONTAL | Creates a horizontal line.   |
| Wx::LI_VERTICAL   | Creates a vertical line.     |

## Code Example

A simple code example where we create two StaticLine widgets to add some style into our window. It’s a simple widget and 
has little practical purpose besides simply serving as a separator between widget and adding some decor to your window.

```ruby
require 'wx'

class MyWindow < Wx::Frame
  def initialize(title)
    super(nil, title: title, size: [400, 300])
    @panel = Wx::Panel.new(self)

    Wx::StaticLine.new(@panel, pos: [20, 20], size: [360,1])

    Wx::StaticText.new(@panel, label: 'Hello World!', pos: [160, 120])
    Wx::StaticText.new(@panel, label: 'Welcome to the wxRuby3 Wiki!', pos: [130, 140])

    Wx::StaticLine.new(@panel, pos: [20, 240], size: [360,1])
    
    centre
  end
end

Wx::App.run do
  window = MyWindow.new("wxRuby StaticLine Guide")
  window.show
end
```

The output:

![screenshot1](assets/howto-staticline-widget-1.png)

## Changing Alignment

Let’s try changing the alignment on our StaticLine widgets to make them vertical. In addition to changing the style to 
`Wx::LI_VERTICAL` option the size needs to be specified in accordance with the alignment as well.
So for a vertical line instead of specifying a size like `[300, 1]` a size value like `[1, 300]` would need to be used.


```ruby
require 'wx'

class MyWindow < Wx::Frame
  def initialize(title)
    super(nil, title: title, size: [400, 300])
    @panel = Wx::Panel.new(self)

    Wx::StaticLine.new(@panel, pos: [20,20], size: [1,220], style: Wx::LI_VERTICAL)
    Wx::StaticLine.new(@panel, pos: [20, 20], size: [360,1])

    Wx::StaticText.new(@panel, label: 'Hello World!', pos: [160, 120])
    Wx::StaticText.new(@panel, label: 'Welcome to the wxRuby3 Wiki!', pos: [130, 140])

    Wx::StaticLine.new(@panel, pos: [380,20], size: [1,220], style:  Wx::LI_VERTICAL)
    Wx::StaticLine.new(@panel, pos: [20, 240], size: [360,1])
    
    centre
  end
end

Wx::App.run do
  window = MyWindow.new("wxRuby StaticLine Guide")
  window.show
end
```

The output:

![screenshot2](assets/howto-staticline-widget-2.png)
