
<img align="center" src="assets/logo-header.png">
 &nbsp;&nbsp;&nbsp;&nbsp; [[About|Home]] &nbsp;&nbsp;&nbsp;&nbsp; [[HowTo]] &nbsp;&nbsp;&nbsp;&nbsp; [[User Guide|user-guide-:-introduction]] &nbsp;&nbsp;&nbsp;&nbsp; <a href="https://mcorino.github.io/wxRuby3">Reference documentation<a/>

***

# Common runtime questions

## How do Windows get destroyed?

Generally speaking top level windows except dialogs are destroyed when closed (or explicitly destroyed by calling `#destroy`)
and all their child windows are destroyed at that moment.

Please see the user guide chapters [[wxRuby Life Cycles|User-Guide-:-wxRuby-Life-Cycles]] (especially the 
[[Windows|User-Guide-:-wxRuby-Life-Cycles#windows]] section) and [[wxRuby Dialogs|User-Guide-:-Dialogs]] for
detailed information.

## Why does my control get so big?

Toplevel windows like [Wx::Frame](https://mcorino.github.io/wxRuby3/Wx/Frame.html) with a single, unique, child window will
resize the child window to fill all the available space by default (irrespective of the fact whether the child window itself
has any child windows or not).

That is why code like this:
```ruby
    frame = Wx::Frame.new(nil, 'Test Frame')
    Wx::Button.new(frame, 'Hello world!', pos: [10,10], size: [80,30])
    frame.show
```
will show a frame with a button completely filling up the entire client area instead of showing
a button of 80 by 30 pixels.

This is default behaviour accommodates the far more usual approach of creating frames with a [Wx::Panel](https://mcorino.github.io/wxRuby3/Wx/Panel.html)
as its single, unique, child window into which all controls are added like this:
```ruby
    frame = Wx::Frame.new(nil, 'Test Frame')
    panel = Wx::Panel.new(frame) 
    Wx::Button.new(panel, 'Hello world!', pos: [10,10], size: [80,30])
    frame.show
```

> **NOTE**
> Be aware that fixed positioning/sizing of controls is strongly discouraged  as this won’t work correctly on all 
> platforms and on all the different screens, using different resolutions.<br>
> Please use sizers (see [Wx::Sizer](https://mcorino.github.io/wxRuby3/Wx/Sizer.html) and related classes documentation) 
> for positioning (and sizing) them instead.

## How to create and use custom events?

See the `test_event_handling` regression test and/or the following samples:
- `event/event.rb` ('Event samples' -> 'wxRuby event handling example')
- `event/threaded.rb` ('Event samples' -> 'wxRuby threading example')

## How do I control the TAB order of the window controls?

Use the [Wx::Window#move_before_in_tab_order](https://mcorino.github.io/wxRuby3/Wx/Window.html#move_before_in_tab_order-instance_method) 
or [Wx::Window#move_after_in_tab_order](https://mcorino.github.io/wxRuby3/Wx/Window.html#move_after_in_tab_order-instance_method) methods
to change the position of a child window in the TAB order.<br>
By default the TAB order is the same as the order of creation.

## Why does my dialog not close after I press `[ESC]`?

Dialogs only close on pressing `[ESC]` if and only if they have a button with id `Wx::ID_CANCEL`.
