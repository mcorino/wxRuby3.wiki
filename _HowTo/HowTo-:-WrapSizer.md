
<img align="center" src="assets/logo-header.png">
 &nbsp;&nbsp;&nbsp;&nbsp; [[About|Home]] &nbsp;&nbsp;&nbsp;&nbsp; [[FAQ|Frequently-Asked-Questions]] &nbsp;&nbsp;&nbsp;&nbsp; [[User Guide|User-Guide]] &nbsp;&nbsp;&nbsp;&nbsp; <a href="https://mcorino.github.io/wxRuby3">Reference documentation<a/>

***

# wxRuby WrapSizer Tutorial

In this tutorial, we will discuss the wxRuby [WrapSizer](https://mcorino.github.io/wxRuby3/Wx/WrapSizer.html) Layout Sizer.

The BoxSizer is one of the sizers in wxRuby designed to help with the layout management of widgets in the window. The
WrapSizer is a variant of the BoxSizer, with a single but rather significant difference.

A WrapSizer lays out its items in a sequence in a single direction (horizontal or vertical), like a BoxSizer as long as 
there is space available in that direction.
Once all available space in the primary direction has been used however, a new sequence is added and items are added there. 
So a WrapSizer has a primary orientation for adding items, and adds sequences (rows or columns) as needed in the secondary 
direction.

## wxRuby WrapSizer Example

In this example, we’ll demonstrate a simple use of the WrapSizer layout in wxRuby.

We create the WrapSizer, which takes a mandatory orientation argument and an optional flag argument. The orientation 
is either Wx::VERTICAL or Wx::HORIZONTAL (just like the BoxSizer). The optional second argument is a flag value 
(`Wx::WRAPSIZER_DEFAULT_FLAGS`) for which we pass in 0 in this case 
(see [Wx::WrapSizer#initialize](https://mcorino.github.io/wxRuby3/Wx/WrapSizer.html#initialize-instance_method) for more details on this flag).

```ruby
sizer = Wx::WrapSizer.new(Wx::HORIZONTAL, 0) # or Wx::HWrapSizer.new(0)
```

> **Note**: wxRuby provides two simple but useful shortcut derivatives that will make code easier to write and read: [Wx::HWrapSizer](https://mcorino.github.io/wxRuby3/Wx/HWrapSizer.html) and [Wx::VWrapSizer](https://mcorino.github.io/wxRuby3/Wx/VWrapSizer.html)

Now we add in a bunch of widgets.

```ruby
15.times do |i|
  sizer.add(Wx::CheckBox.new(@panel, label: "Option #{'%.2i' % (i+1)}"), 0, Wx::ALL, 12)
end
```

Finally, we set the WrapSizer to the panel.

```ruby
@panel.sizer = sizer
```

The complete code and output is as follows.

```ruby
require 'wx'

class MyWindow < Wx::Frame
  def initialize(title)
    super(nil, title: title)
    @panel = Wx::Panel.new(self)

    sizer = Wx::WrapSizer.new(Wx::HORIZONTAL, 0) # or Wx::HWrapSizer.new(0)

    15.times do |i|
      sizer.add(Wx::CheckBox.new(@panel, label: "Option #{'%.2i' % (i+1)}"), 0, Wx::ALL, 12)
    end

    @panel.sizer = sizer

    centre
  end
end

Wx::App.run do
  window = MyWindow.new("wxRuby WrapSizer Guide")
  window.show
end
```

The output:

![screenshot1](assets/howto-wrapsizer-1.png)

## Other Sizers in wxRuby

There are many other Sizers in wxRuby that you can use instead of WrapSizer. In fact, the best layouts are often the result 
of combining several different types of Sizers. This can be done by simply nesting them into each other. There is no 
limitation to this ability. 

- [[BoxSizer|HowTo-:-BoxSizer]]
- [[StaticBoxSizer|HowTo-:-StaticBoxSizer]] (another variant of BoxSizer)
- [[GridSizer|HowTo-:-GridSizer]]
- [[FlexGridSizer|HowTo-:-FlexGridSizer]] (a variant of GridSizer)
- [[GridBagSizer|HowTo-:-GridBagSizer]] (a variant of FlexGridSizer)

You can learn more about these sizers by reading the guide on [[layout managers in wxRuby|HowTo-:-Layout-widgets-with-Sizers]].
