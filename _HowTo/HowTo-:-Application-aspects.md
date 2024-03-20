
<img align="center" src="assets/logo-header.png">
 &nbsp;&nbsp;&nbsp;&nbsp; [[About|Home]] &nbsp;&nbsp;&nbsp;&nbsp; [[FAQ|Frequently-Asked-Questions]] &nbsp;&nbsp;&nbsp;&nbsp; [[User Guide|user-guide-:-introduction]] &nbsp;&nbsp;&nbsp;&nbsp; <a href="https://mcorino.github.io/wxRuby3">Reference documentation<a/>

***

# Application Structure

To get a wxRuby application going, you will need to derive a [Wx::App](https://mcorino.github.io/wxRuby3/Wx/App.html) 
class and implement [Wx::App#on_init](https://mcorino.github.io/wxRuby3/Wx/App.html#on_init-instance_method) in which you 
will typically create your application main top-level window.

This window can be a [Wx::Frame](https://mcorino.github.io/wxRuby3/Wx/Frame.html) or a [Wx::Dialog](https://mcorino.github.io/wxRuby3/Wx/Dialog.html) 
and may contain one or more instances of classes such as [Wx::Panel](https://mcorino.github.io/wxRuby3/Wx/Panel.html), 
[Wx::SplitterWindow](https://mcorino.github.io/wxRuby3/Wx/SplitterWindow.html) or other windows and controls. These 
windows can be created from Ruby code or loaded from resource definitions in XRC format.

A frame can have a [Wx::MenuBar](https://mcorino.github.io/wxRuby3/Wx/MenuBar.html), a [Wx::ToolBar](https://mcorino.github.io/wxRuby3/Wx/ToolBar.html), 
a [Wx::StatusBar](https://mcorino.github.io/wxRuby3/Wx/StatusBar.html), and a [Wx::Icon](https://mcorino.github.io/wxRuby3/Wx/Icon.html) 
for when the frame is iconized.

A [Wx::Panel](https://mcorino.github.io/wxRuby3/Wx/Panel.html) is used to place controls (classes derived from 
[Wx::Control](https://mcorino.github.io/wxRuby3/Wx/Control.html)) which are used for user interaction. Examples 
of controls are [Wx::Button](https://mcorino.github.io/wxRuby3/Wx/Button.html), [Wx::CheckBox](https://mcorino.github.io/wxRuby3/Wx/CheckBox.html), 
[Wx::Choice](https://mcorino.github.io/wxRuby3/Wx/Choice.html), [Wx::ListBox](https://mcorino.github.io/wxRuby3/Wx/ListBox.html), 
[Wx::RadioBox](https://mcorino.github.io/wxRuby3/Wx/RadioBox.html), and [Wx::Slider](https://mcorino.github.io/wxRuby3/Wx/Slider.html). 
Such controls need to be positioned correctly – and also repositioned when the top-level window is resized by the user – 
and to do this you use [Wx::Sizer](https://mcorino.github.io/wxRuby3/Wx/Sizer.html)-derived classes, such as 
[Wx::BoxSizer](https://mcorino.github.io/wxRuby3/Wx/BoxSizer.html) and [Wx::FlexGridSizer](https://mcorino.github.io/wxRuby3/Wx/FlexGridSizer.html), 
to layout everything correctly.

Instances of [Wx::Dialog](https://mcorino.github.io/wxRuby3/Wx/Dialog.html) can also be used for controls and they have 
the advantage of not requiring a separate panel inside them.

Instead of creating a dialog box and populating it with items, it is possible to choose one of the convenient common 
dialog classes, such as [Wx::MessageDialog](https://mcorino.github.io/wxRuby3/Wx/MessageDialog.html) and 
[Wx::FileDialog](https://mcorino.github.io/wxRuby3/Wx/FileDialog.html).

# Drawing on the Screen

You never draw directly onto a window – you use either one of the older device context (DC) classes or the newer 
graphics context (GC) one, that support features such as alpha transparency or anti-aliasing. [Wx::DC](https://mcorino.github.io/wxRuby3/Wx/DC.html) 
is the base for [Wx::ClientDC](https://mcorino.github.io/wxRuby3/Wx/ClientDC.html), [Wx::PaintDC](https://mcorino.github.io/wxRuby3/Wx/PaintDC.html), 
[Wx::MemoryDC](https://mcorino.github.io/wxRuby3/Wx/MemoryDC.html), [Wx::BufferedDC](https://mcorino.github.io/wxRuby3/Wx/BufferedDC.html),
[Wx::BufferedPaintDC](https://mcorino.github.io/wxRuby3/Wx/BufferedPaintDC.html), [Wx::AutoBufferedPaintDC](https://mcorino.github.io/wxRuby3/Wx/AutoBufferedPaintDC.html),
[Wx::PostScriptDC](https://mcorino.github.io/wxRuby3/Wx/PostScriptDC.html), [Wx::ScreenDC](https://mcorino.github.io/wxRuby3/Wx/ScreenDC.html), 
[Wx::MirrorDC](https://mcorino.github.io/wxRuby3/Wx/MirrorDC.html), [Wx::SVGFileDC](https://mcorino.github.io/wxRuby3/Wx/SVGFileDC.html),
[Wx::GCDC](https://mcorino.github.io/wxRuby3/Wx/GCDC.html) and [Wx::PrinterDC](https://mcorino.github.io/wxRuby3/Wx/PrinterDC.html). If your
drawing functions have [Wx::DC](https://mcorino.github.io/wxRuby3/Wx/DC.html) as a parameter, you can pass any of these 
DCs to the function, and thus use the same code to draw to several different devices. You can draw using the member 
functions of [Wx::DC](https://mcorino.github.io/wxRuby3/Wx/DC.html, such as [Wx::DC#draw_line](https://mcorino.github.io/wxRuby3/Wx/DC.html#draw_line-instance_method) 
and [Wx::DC#draw_text](https://mcorino.github.io/wxRuby3/Wx/DC.html#draw_text-instance_method). Control colour on a window 
([Wx::Colour](https://mcorino.github.io/wxRuby3/Wx/Colour.html))) with brushes ([Wx::Brush](https://mcorino.github.io/wxRuby3/Wx/Brush.html)) 
and pens ([Wx::Pen](https://mcorino.github.io/wxRuby3/Wx/Pen.html)).

With [Wx::GraphicsContext](https://mcorino.github.io/wxRuby3/Wx/GraphicsContext.html), you create it using one of the 
methods of [Wx::GraphicsRenderer](https://mcorino.github.io/wxRuby3/Wx/GraphicsRenderer.html) and then construct your drawing 
from [Wx::GraphicsPath](https://mcorino.github.io/wxRuby3/Wx/GraphicsPath.html) objects, finally using 
[Wx::GraphicsContext#stroke_path](https://mcorino.github.io/wxRuby3/Wx/GraphicsContext.html#stroke_path-instance_method) 
or [Wx::GraphicsContext#fill_path](https://mcorino.github.io/wxRuby3/Wx/GraphicsContext.html#fill_path-instance_method).

# Event Handling

GUI programs spend most of their time waiting for the user-initiated events – and then processing them. To do it, you 
use either one of the named event connector methods (like [Wx::EvtHandler#evt_menu](https://mcorino.github.io/wxRuby3/Wx/EvtHandler.html#evt_menu-instance_method), 
[Wx::EvtHandler#evt_button](https://mcorino.github.io/wxRuby3/Wx/EvtHandler.html#evt_button-instance_method) etc.) or 
[Wx::EvtHandler#connect](https://mcorino.github.io/wxRuby3/Wx/EvtHandler.html#connect-instance_method) to specify the handler for an 
event of the given time. Event handlers receive the object describing the event, such as [Wx::KeyEvent](https://mcorino.github.io/wxRuby3/Wx/KeyEvent.html) 
or [Wx::MouseEvent](https://mcorino.github.io/wxRuby3/Wx/MouseEvent.html), 
and perform whichever action corresponds to it. See [[events handling overview|User-Guide-:-wxRuby-Event-Handling]] for much more information about this subject.
