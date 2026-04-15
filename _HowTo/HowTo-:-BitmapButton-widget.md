
<img align="center" src="assets/logo-header.png">
 &nbsp;&nbsp;&nbsp;&nbsp; [[About|Home]] &nbsp;&nbsp;&nbsp;&nbsp; [[FAQ|Frequently-Asked-Questions]] &nbsp;&nbsp;&nbsp;&nbsp; [[User Guide|User-Guide]] &nbsp;&nbsp;&nbsp;&nbsp; <a href="https://mcorino.github.io/wxRuby3">Reference documentation</a>

***

# wxRuby BitmapButton Widget

This wxRuby guide demonstrates how to use the [Wx::BitmapButton](https://mcorino.github.io/wxRuby3/Wx/BitmapButton.html) widget with it’s various styles, features and functions. A
complete list of options will be included here together with code examples for your convenience.

## wxRuby BitmapButton syntax

The syntax for creating a BitmapButton widget in wxRuby is as follows:

```ruby
myButton = Wx::BitmapButton.new(parent, id, bitmap, pos, size, style, validator, name)
```

Parameter descriptions:

- **parent** : Wx::Window<br>the parent window (widget) such as a Wx::Panel.
- **id** : Integer<br>Button ID. `Wx::ID_ANY` indicates a default value.
- **bitmap** : `Wx::BitmapBundle` | `Wx::Bitmap` | `Wx::Icon` | `Wx::Image`<br>Bitmap to be displayed.
- **pos** : Array(Integer,Integer) or [Wx::Point](https://mcorino.github.io/wxRuby3/Wx/Point.html)<br>Optional coordinates for the position of the topleft corner of the button. Default is `Wx::DEFAULT_POSITION`.
- **size** : Array(Integer,Integer) or [Wx::Size](https://mcorino.github.io/wxRuby3/Wx/Size.html)<br>Optional dimensions of the button. Default is `Wx::DEFAULT_SIZE`.
- **style** : Integer<br>Optional styling mask for the button (such as alignment). Default is 0.
- **validator** : [Wx::Validator](https://mcorino.github.io/wxRuby3/Wx/Validator.html)<br>Optional Window validator. Default is nil.
- **name** : String<br>Optional window name. Default is Wx::BUTTON_NAME_STR.

> **Note**: As with all windows, keyword constructor alternatives for all arguments but the 'parent' argument are available. See [[here|User-Guide-:-wxRuby-Extensions#keyword-constructors]] for more information.

## BitmapButton Styles

Available styles for the BitmapButton widget:

| Button Style      | Description                     |
|-------------------|---------------------------------|
| Wx::BU_LEFT       | Aligns the bitmap to the left   |
| Wx::BU_TOP        | Aligns the bitmap to the top    |
| Wx::BU_RIGHT      | Aligns the bitmap to the left   |
| Wx::BU_BOTTOM     | Aligns the bitmap to the bottom |

## Example Code

In this example we will create two BitmapButtons and assign two bitmap images to them.

Using the [Wx.Bitmap](https://mcorino.github.io/wxRuby3/Wx.html#Bitmap-class_method) method we can load a bitmap image 
into our code, ready for use.

```ruby
require 'wx'

class MyWindow < Wx::Frame
  def initialize(title)
    super(nil, title: title, size: [400, 300])
    @panel = Wx::Panel.new(self)

    openBitmap = Wx.Bitmap(:open)
    saveBitmap = Wx.Bitmap(:save)

    button1 = Wx::BitmapButton.new(@panel, bitmap: openBitmap, pos: [50, 50])
    button2 = Wx::BitmapButton.new(@panel, bitmap: saveBitmap, pos: [150, 50])
    
    centre
  end
end

Wx::App.run do
  window = MyWindow.new("wxRuby BitmapButton Guide")
  window.show
end
```

> **Note**: To run this example you will need the bitmap files too. Download those [here](assets/open.xpm) and [here](assets/save.xpm). 

Output of the above code:

![screenshot1](assets/howto-bitmapbutton-widget-1.png)

> **Note**<br>
> Bitmap buttons have been somewhat replaced by the Button widget which now includes functionality for adding Bitmap 
> images as well. It has the added benefit of displaying both text and an image alongside each other.
>
