
<img align="center" src="assets/logo-header.png">
 &nbsp;&nbsp;&nbsp;&nbsp; [[About|Home]] &nbsp;&nbsp;&nbsp;&nbsp; [[FAQ|Frequently-Asked-Questions]] &nbsp;&nbsp;&nbsp;&nbsp; [[User Guide|User-Guide]] &nbsp;&nbsp;&nbsp;&nbsp; <a href="https://mcorino.github.io/wxRuby3">Reference documentation<a/>

***

# wxRuby MenuBar Widget and Menus

This wxRuby guide demonstrates how to create a menu using [Wx::Menu](https://mcorino.github.io/wxRuby3/Wx/Menu.html) and 
[Wx::MenuBar](https://mcorino.github.io/wxRuby3/Wx/MenuBar.html) widgets, alongside it’s various styles, features and 
methods. A complete list of options will be included here, alongside several code examples for your convenience.

## Creating a simple menu

In this example we’ll create a simple menubar with a `File` menu.

```ruby
require 'wx'

class MyWindow < Wx::Frame
  def initialize(title)
    super(nil, title: title)
    @panel = Wx::Panel.new(self)

    #----------------
    menuBar = Wx::MenuBar.new

    fileMenu = Wx::Menu.new
    newFileItem  = fileMenu.append(Wx::ID_NEW,  "&New\tCTRL+N",  'Create New File')
    openFileItem = fileMenu.append(Wx::ID_OPEN, "&Open\tCTRL+O", 'Open File')
    saveFileItem = fileMenu.append(Wx::ID_SAVE, "&Save\tCTRL+S", 'Save File')

    evt_menu(newFileItem, :new_file)
    evt_menu(openFileItem, :open_file)
    evt_menu(saveFileItem, :save_file)

    menuBar.append(fileMenu, 'File')
    #----------------

    self.set_menu_bar(menuBar)
    
    centre
  end
  
  def new_file(_)
    puts 'New File'
  end

  def open_file(_)
    puts 'Open File'
  end

  def save_file(_)
    puts 'Save File'
  end
  
end

Wx::App.run do
  window = MyWindow.new("wxRuby MenuBar Guide")
  window.show
end
```

### Step by step

We start off by creating a [Wx::MenuBar](https://mcorino.github.io/wxRuby3/Wx/MenuBar.html) called `menuBar`. Any menus 
that we create later will be added into this menubar.

```ruby
    menuBar = Wx::MenuBar.new
```

Next we create a [Wx::Menu](https://mcorino.github.io/wxRuby3/Wx/Menu.html) called `fileMenu` with a bunch of file 
related commands. We create three [Wx::MenuItem](https://mcorino.github.io/wxRuby3/Wx/MenuItem.html)s 
for this menu using the [append](https://mcorino.github.io/wxRuby3/Wx/MenuBar.html#append-instance_method) method (the 
[append](https://mcorino.github.io/wxRuby3/Wx/MenuBar.html#append-instance_method) method returns a menu item).

The [append](https://mcorino.github.io/wxRuby3/Wx/MenuBar.html#append-instance_method) method takes three parameters. 
The first parameter is the ID of the menu item. We’ve used the standard ID’s for `New`, `Open` and `Save`. The second 
parameter takes a string for the text to appear on the menu item (the `"\tCTRL + N"` part is for the shortcut).<br>
Lastly, the third parameter is the “help message” text which will appear if a status bar is present (optional).

```ruby
    fileMenu = Wx::Menu.new
    newFileItem  = fileMenu.append(Wx::ID_NEW,  "&New\tCTRL+N",  'Create New File')
    openFileItem = fileMenu.append(Wx::ID_OPEN, "&Open\tCTRL+O", 'Open File')
    saveFileItem = fileMenu.append(Wx::ID_SAVE, "&Save\tCTRL+S", 'Save File')
```

Next we connect our menu items to the `Wx::EVT_MENU` event and the appropriate methods which we want called.

To make things easier, just remember the first parameter will always be the [Wx::MenuItem](https://mcorino.github.io/wxRuby3/Wx/MenuItem.html) 
(or it's ID) we are connecting and the second will be the method (or a block) we want called when the menu item is clicked.

```ruby
    evt_menu(newFileItem, :new_file)
    evt_menu(openFileItem, :open_file)
    evt_menu(saveFileItem, :save_file)
```

Lastly, we append the `File` [Wx::Menu](https://mcorino.github.io/wxRuby3/Wx/Menu.html) instance to the 
[Wx::MenuBar](https://mcorino.github.io/wxRuby3/Wx/MenuBar.html, then attach the [Wx::MenuBar](https://mcorino.github.io/wxRuby3/Wx/MenuBar.html) 
to the frame using [set_menu_bar](https://mcorino.github.io/wxRuby3/Wx/Frame.html#set_menu_bar-instance_method) (it won’t appear in the window otherwise).

```ruby
    menuBar.append(fileMenu, 'File')
    #----------------

    self.set_menu_bar(menuBar)
```

The output of the above code with the `File` menu opened:

![screenshot1](assets/howto-menubar-widget-1.png)

> **Note:** On most systems, using the proper ID’s will automatically insert proper images and shortcuts into the menu items.

## Creating a Submenu

Here we will create a submenu, which is basically a menu within a menu.

All we have to do is create a new Wx::Menu, add some items to it, and then use the [append_sub_menu](https://mcorino.github.io/wxRuby3/Wx/Menu.html#append_sub_menu-instance_method) 
method on our parent menu. The [append_sub_menu](https://mcorino.github.io/wxRuby3/Wx/Menu.html#append_sub_menu-instance_method) 
method takes two parameters, the submenu to be appended, and the name of the submenu.

```ruby
require 'wx'

class MyWindow < Wx::Frame
  def initialize(title)
    super(nil, title: title)
    @panel = Wx::Panel.new(self)

    #----------------
    menuBar = Wx::MenuBar.new

    fileMenu = Wx::Menu.new
    newFileItem  = fileMenu.append(Wx::ID_NEW,  "&New\tCTRL+N",  'Create New File')
    openFileItem = fileMenu.append(Wx::ID_OPEN, "&Open\tCTRL+O", 'Open File')
    saveFileItem = fileMenu.append(Wx::ID_SAVE, "&Save\tCTRL+S", 'Save File')
    
    subMenu = Wx::Menu.new
    subMenu.append(Wx::ID_ANY, 'Recent Files', 'View Recent Files')
    subMenu.append(Wx::ID_ANY, 'Import File', 'Import external file')
    subMenu.append(Wx::ID_ANY, 'Export File')

    fileMenu.append_sub_menu(subMenu, 'File Options')

    menuBar.append(fileMenu, 'File')
    #----------------

    self.set_menu_bar(menuBar)
    
    centre
  end
  
end

Wx::App.run do
  window = MyWindow.new("wxRuby MenuBar Guide")
  window.show
end
```

We’ve used the default ID `Wx::ID_ANY` because there are no standard ID’s which are available for making these new menu 
items.

The output with the sub menu opened:

![screenshot2](assets/howto-menubar-widget-2.png)

## Appending other Items

In this example code we make some small changes. Instead of using [append](https://mcorino.github.io/wxRuby3/Wx/Menu.html#append-instance_method) 
we use [append_check_item](https://mcorino.github.io/wxRuby3/Wx/Menu.html#append_check_item-instance_method), 
[append_radio_item](https://mcorino.github.io/wxRuby3/Wx/Menu.html#append_radio_item-instance_method) and 
[append_separator](https://mcorino.github.io/wxRuby3/Wx/Menu.html#append_separator-instance_method), which will add a 
[Wx::CheckBox](https://mcorino.github.io/wxRuby3/Wx/CheckBox.html), a [Wx::RadioButton](https://mcorino.github.io/wxRuby3/Wx/RadioButton.html) 
and a separator line respectively.

The syntax for [append_check_item](https://mcorino.github.io/wxRuby3/Wx/Menu.html#append_check_item-instance_method) and
[append_radio_item](https://mcorino.github.io/wxRuby3/Wx/Menu.html#append_radio_item-instance_method) is identical to 
that of [append](https://mcorino.github.io/wxRuby3/Wx/Menu.html#append-instance_method), whereas 
[append_separator](https://mcorino.github.io/wxRuby3/Wx/Menu.html#append_separator-instance_method) expects no parameters.

```ruby
require 'wx'

class MyWindow < Wx::Frame
  def initialize(title)
    super(nil, title: title)
    @panel = Wx::Panel.new(self)

    #----------------
    menuBar = Wx::MenuBar.new

    fileMenu = Wx::Menu.new
    newFileItem  = fileMenu.append(Wx::ID_NEW,  "&New\tCTRL+N",  'Create New File')
    openFileItem = fileMenu.append(Wx::ID_OPEN, "&Open\tCTRL+O", 'Open File')
    saveFileItem = fileMenu.append(Wx::ID_SAVE, "&Save\tCTRL+S", 'Save File')
    
    subMenu = Wx::Menu.new
    subMenu.append_check_item(Wx::ID_ANY, 'Auto Save', 'Auto Save every 5 mins')
    subMenu.append_check_item(Wx::ID_ANY, 'Dark Mode', 'Enable Dark Theme')
    subMenu.append_check_item(Wx::ID_ANY, 'Enlarge Text', 'Increase Text Size')
    subMenu.append_separator
    subMenu2 = Wx::Menu.new
    subMenu2.append_radio_item(Wx::ID_ANY, 'Auto Save every 5 mins')
    subMenu2.append_radio_item(Wx::ID_ANY, 'Auto Save every 10 mins')
    subMenu2.append_radio_item(Wx::ID_ANY, 'Auto Save every 15 mins')

    subMenu.append_sub_menu(subMenu2, 'Auto Save')
    
    fileMenu.append_sub_menu(subMenu, 'Project Options')

    menuBar.append(fileMenu, 'File')
    #----------------

    self.set_menu_bar(menuBar)
    
    centre
  end
  
end

Wx::App.run do
  window = MyWindow.new("wxRuby MenuBar Guide")
  window.show
end
```

The output with the full menu opened:

![screenshot3](assets/howto-menubar-widget-3.png)

## Using MenuItem

Besides the [Wx::Menu](https://mcorino.github.io/wxRuby3/Wx/Menu.html) and [Wx::MenuBar](https://mcorino.github.io/wxRuby3/Wx/MenuBar.html) 
classes, we also have [Wx::MenuItem](https://mcorino.github.io/wxRuby3/Wx/MenuItem.html). Normally we do not need to explicitly 
define one of these, as the `append...` methods return a Wx::MenuItem object. If you wish to create the Wx::MenuItem 
separately though, the below example will show you how (we also use the [set_bitmap](https://mcorino.github.io/wxRuby3/Wx/MenuItem.html#set_bitmap-instance_method) method to attach an alternate bitmap image).

```ruby
require 'wx'

class MyWindow < Wx::Frame
  def initialize(title)
    super(nil, title: title)
    @panel = Wx::Panel.new(self)

    #----------------
    menuBar = Wx::MenuBar.new

    fileMenu = Wx::Menu.new
    exitItem = Wx::MenuItem.new(fileMenu, Wx::ID_EXIT, "&Quit\tCtrl+Q")
    exitItem.set_bitmap(Wx::ArtProvider.get_bitmap(Wx::ART_CLOSE, Wx::ART_MENU))
    fileMenu.append(exitItem)

    evt_menu(exitItem, :on_quit)

    menuBar.append(fileMenu, 'File')
    #----------------

    self.set_menu_bar(menuBar)
    
    centre
  end
  
  def on_quit(_)
    puts 'Exit Window'
    close
  end
  
end

Wx::App.run do
  window = MyWindow.new("wxRuby MenuBar Guide")
  window.show
end
```

The output:

![screenshot4](assets/howto-menubar-widget-4.png)

## Menu Methods

A list of useful methods which can be used on the Wx::Menu objects.

| Method                                                                                                                 | Description                                                                                                                                                                                 |
|------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [append(id, label, help, kind)](https://mcorino.github.io/wxRuby3/Wx/Menu.html#append-instance_method)                 | Appends a menu item to the menu.                                                                                                                                                            |
| [append_check_item(id, label, help)](https://mcorino.github.io/wxRuby3/Wx/Menu.html#append_check_item-instance_method) | Appends a CheckBox Item to the menu.                                                                                                                                                        |
| [append_radio_item(id, label, help)](https://mcorino.github.io/wxRuby3/Wx/Menu.html#append_radio_item-instance_method) | Appends a RadioButton Item to the menu                                                                                                                                                      |
| [append_separator](https://mcorino.github.io/wxRuby3/Wx/Menu.html#append_separator-instance_method)                    | Appends a separator to the menu                                                                                                                                                             |
| [append_sub_menu(menu, label, help)](https://mcorino.github.io/wxRuby3/Wx/Menu.html#append_sub_menu-instance_method)   | Appends another menu as a submenu.                                                                                                                                                          |
| [break_](https://mcorino.github.io/wxRuby3/Wx/Menu.html#break_-instance_method)                                        | Adds a break into the menu, causing the next menu item to appear in a new column.                                                                                                           |
| [delete(id)](https://mcorino.github.io/wxRuby3/Wx/Menu.html#delete-instance_method)                                    | Deletes the menu item with the specified ID.                                                                                                                                                |
| [enable(id, enable)](https://mcorino.github.io/wxRuby3/Wx/Menu.html#enable-instance_method)                            | Enables/Disables the menu item with the specified ID.                                                                                                                                       |
| [get_label(id)](https://mcorino.github.io/wxRuby3/Wx/Menu.html#get_label-instance_method)                              | Returns the string value of the text of the menu item with the specified ID.                                                                                                                |
| [insert(pos, menu_item)](https://mcorino.github.io/wxRuby3/Wx/Menu.html#insert-instance_method)                        | Inserts an item at the specified index (similar variants exist for other items, like [insert_check_item](https://mcorino.github.io/wxRuby3/Wx/Menu.html#insert_check_item-instance_method)) |
| [set_label(id, label)](https://mcorino.github.io/wxRuby3/Wx/Menu.html#set_label-instance_method)                       | Sets the label of the menu item with the specified ID.                                                                                                                                      |

## MenuBar Methods

A list of useful methods which can be used on the MenuBar widget.

| Method                                                                                                                                                                         | Description                                                              |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| [enable_top(pos, enable)](https://mcorino.github.io/wxRuby3/Wx/MenuBar.html#enable_top-instance_method)                                                                        | Enables/Disables the menu at the given index.                            |
| [get_menu(pos)](https://mcorino.github.io/wxRuby3/Wx/MenuBar.html#get_menu-instance_method)                                                                                    | Returns the menu at the given index.                                     |
| [get_menu_count](https://mcorino.github.io/wxRuby3/Wx/MenuBar.html#get_menu_count-instance_method)                                                                             | Returns the number of menus in the menu bar                              |
| [insert(pos, menu, title)](https://mcorino.github.io/wxRuby3/Wx/MenuBar.html#insert-instance_method)                                                                           | Inserts a menu item at the given index, with the specified name (title). |
