
<img align="center" src="assets/logo-header.png">
 &nbsp;&nbsp;&nbsp;&nbsp; [[About|Home]] &nbsp;&nbsp;&nbsp;&nbsp; [[HowTo]] &nbsp;&nbsp;&nbsp;&nbsp; [[User Guide|user-guide-:-introduction]] &nbsp;&nbsp;&nbsp;&nbsp; <a href="https://mcorino.github.io/wxRuby3">Reference documentation<a/>

***

# WXMSW Questions

## Which Windows versions are supported?

In principle any recent Windows version (>= Windows XP) is most likely supported but wxRuby3
has only been tested on Windows 10 versions.

## Why does my application look blurry?

The most likely reason is that you have a High DPI display but your application does not state High DPI support. 
Please see [High DPI Support in wxWidgets Overview](https://docs.wxwidgets.org/trunk/overview_high_dpi.html). If you need more information about High DPI on Windows, 
please read [Microsoft Windows High DPI Guide](https://docs.microsoft.com/en-us/windows/win32/hidpi/high-dpi-desktop-application-development-on-windows).

## Why are menu hotkeys or shortcuts not working in my application?

This can happen if you have a child window intercepting Wx::EVT_CHAR events and swallowing all keyboard input. 
You should ensure that [Wx::Event#skip](https://mcorino.github.io/wxRuby3/Wx/Event.html#skip-instance_method) is called 
for all input that isn’t used by the event handler.

It can also happen if you append the submenu to the parent menu before you have added your menu items. Append submenus 
after adding menu items, or accelerators may not register properly.

## How to get HWND of a Wx::Window object?

Short answer: you can't.<br>
Long(er) answer: in Ruby being able to retrieve native handles has no practical use so this functionality is not available
(in any port).

## How do I handle Windows messages in my wxRuby program?

Short answer: you can't.<br>
Long(er) answer: this would require far more platform specific interfacing than advisable for a Ruby application and is
therefor not supported. If you need that level of platform specific interaction, stick to wxWidgets.

# WXOSX Questions

## Why is my wxRuby app title 'ruby' and not the app's display name I set?

Apple in all it's wisdom (?) has decreed that the standard Apple Application menu (right of the Apple menu icon on the 
menubar) should be titled with the name of (executable) app you are running without providing an (official) API with which
to (reliably) change that at runtime. Since in case of wxRuby the executable/app is the `ruby` interpreter your wxRuby app
will show the title **ruby** for the Application menu.

To workaround this piece of Apple crap wxRuby will insert a disabled menuitem at the start of the Application menu as 
installed for every menubar created followed by a separator. That menuitem will have the app's display name as set for 
the [Wx::App](https://mcorino.github.io/wxRuby3/Wx/App.html#set_app_display_name-instance_method) instance as it's title. This provides some sort of (stunted I grant you) app title in the Application menu. 

Can't we change that

## Where have my About and Exit menu items gone to?

By default the WXOSX port forces standard About and Exit items to conform to the Apple OSX interface guidelines and moves these
items to the standard OSX Application menu.

Any menu item with the `Wx::App.mac_exit_menu_itemid` will be hidden and a standard item to exit the application will be added to 
the OSX Application menu. The 'mac_exit_menu_itemid' is by default assumed to be `Wx::ID_EXIT`, but that can be changed by
[Wx::App.set_mac_exit_menu_itemid](https://mcorino.github.io/wxRuby3/Wx/App.html#set_mac_exit_menu_itemid-class_method).

For the About menu item or the Help menu the wxRuby MacOSX port uses some standard rules to help the engine make the 
right decisions:

- It assumes that the About menu item is part of a Help menu.
- The title of the Help menu is by default assumed to be “&Help”, but you can change it with [Wx::App.set_mac_help_menu_title](https://mcorino.github.io/wxRuby3/Wx/App.html#set_mac_help_menu_title-class_method).
- The item Id of the About menu is by default assumed to be `Wx::ID_ABOUT’, but that can be changed as well with [Wx::App.set_mac_about_menu_itemid](https://mcorino.github.io/wxRuby3/Wx/App.html#set_mac_about_menu_itemid-class_method).
- In case a menu with the `Wx::App.mac_help_menu_title` exists in a menubar and that menu contains a menu item with the 
  `Wx::App.mac_about_menu_itemid` Id the menu item in question will be moved to the OSX Application menu 
- The other items of the wxRuby help menu are appended to the OSX Help menu and the translation of Ids is handled transparently for your application.


# WXGTK Questions

## Does WXGTK have GNOME support?

Currently WXGTK does not have any features that would involve dependence on any desktop environment’s libraries, so 
it can work on GNOME, KDE and with other window managers without installation hassles. Some GNOME and KDE integration 
features are file based, and so may be added without dependence on libraries.

## Why does my simple program using EVT_CHAR not work?

In WXGTK, the frames never get focus and so can never receive CHAR nor KEY events so an `evt_char` handler for a frame 
will be never called. To receive these events, you should create a `Wx::Panel` inside the frame and register the key event 
handlers for the panel, not the frame.

## What can I do about GTK debug messages?

Unfortunately programs using GTK often output scarily looking messages on the standard error stream, which is connected 
to the controlling terminal by default. Please be aware that most of these messages, even those using “CRITICAL” severity, 
are not actually harmful and can be just ignored.

If these messages are annoying for the users of your application (although most users probably won’t see them, as they 
wouldn’t be running the program from the terminal), you can use 
[Wx::App.gtk_suppress_diagnostics](https://mcorino.github.io/wxRuby3/Wx/App.html#gtk_suppress_diagnostics-class_method) 
function to disable them.
