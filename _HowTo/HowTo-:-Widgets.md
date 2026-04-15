
<img align="center" src="assets/logo-header.png">
 &nbsp;&nbsp;&nbsp;&nbsp; [[About|Home]] &nbsp;&nbsp;&nbsp;&nbsp; [[FAQ|Frequently-Asked-Questions]] &nbsp;&nbsp;&nbsp;&nbsp; [[User Guide|User-Guide]] &nbsp;&nbsp;&nbsp;&nbsp; <a href="https://mcorino.github.io/wxRuby3">Reference documentation</a>

***

# wxRuby Widgets

This wxRuby guide describes the common properties of [Wx::Control](https://mcorino.github.io/wxRuby3/Wx/Control.html) 
derived widgets.

## Common widget methods

A list of useful methods which can be used with all widgets (derived from [Wx::Control](https://mcorino.github.io/wxRuby3/Wx/Control.html)).

| Method                                                                                                         | Description                                                                                                                                                                                                                                                                                                                        |
|----------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [set_label(string)](https://mcorino.github.io/wxRuby3/Wx/Control.html#set_label-instance_method)               | Sets the control’s label taking mnemonic notations (`&` prefixed characters) into account.                                                                                                                                                                                                                                         |
| [get_label](https://mcorino.github.io/wxRuby3/Wx/Control.html#get_label-instance_method)                       | Returns the control’s label, as it was passed to `#set_label`.                                                                                                                                                                                                                                                                     |
| [set_label_text(string)](https://mcorino.github.io/wxRuby3/Wx/Control.html#set_label_text-instance_method)     | Sets the control’s label to exactly the given string (no mnemonics handling).                                                                                                                                                                                                                                                      |
| [get_label_text](https://mcorino.github.io/wxRuby3/Wx/Control.html#get_label_text-instance_method)             | Returns the control’s label without mnemonics. Note that because of the stripping of the mnemonics the returned string may differ from the string which was passed to `#set_label` but should always be the same which was passed to `#set_label_text`.                                                                            |
| [set_label_markup(string)](https://mcorino.github.io/wxRuby3/Wx/Control.html#set_label_markup-instance_method) | Sets the controls label to a string using markup. Simple markup supported by this function can be used to apply different fonts or colours to different parts of the control label when supported. If markup is not supported by the control or platform, it is simply stripped and `#set_label` is used with the resulting string. |

## Common widget events

A list of event connector methods which can be used for all widgets (derived from [Wx::Control](https://mcorino.github.io/wxRuby3/Wx/Control.html)).

| Event connector                                                                                       | Description                                                                                                                         |
|-------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| [evt_text_copy](https://mcorino.github.io/wxRuby3/Wx/EvtHandler.html#evt_text_copy-instance_method)   | Connects handler for Wx::EVT_TEXT_COPY event which occurs when some or all of the widgets content was copied to the clipboard.      |
| [evt_text_cut](https://mcorino.github.io/wxRuby3/Wx/EvtHandler.html#evt_text_cut-instance_method)     | Connects handler for Wx::EVT_TEXT_CUT event which occurs when some or all of the widgets content was cut (i.e. copied and deleted). |
| [evt_text_paste](https://mcorino.github.io/wxRuby3/Wx/EvtHandler.html#evt_text_paste-instance_method) | Connects handler for Wx::EVT_TEXT_PASTE event which occurs when clipboard content was pasted into the widget.                       |

> **NOTE**
> The described events will only be generated for widgets with selectable content which currently is only the case for
> text entry widgets (`Wx::TextCtrl`, `Wx::ComboBox` without `Wx::CB_READONLY` and such).
