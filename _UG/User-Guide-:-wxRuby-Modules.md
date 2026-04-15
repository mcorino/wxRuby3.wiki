
<img align="center" src="assets/logo-header.png">
 &nbsp;&nbsp;&nbsp;&nbsp; [[About|Home]] &nbsp;&nbsp;&nbsp;&nbsp; [[HowTo]] &nbsp;&nbsp;&nbsp;&nbsp; [[FAQ|Frequently-Asked-Questions]] &nbsp;&nbsp;&nbsp;&nbsp; <a href="https://mcorino.github.io/wxRuby3">Reference documentation</a>

***

# Introduction

Previous wxRuby implementations provided a single toplevel module approach for the wxRuby API with a single loading
option. Including `require 'wx'` in any application would load the entire wxRuby library and make all classes, module
methods and constants available under the `Wx` toplevel module.

The wxRuby project however implements a more modular approach similar to wxWidgets itself which distributes
implementations over various sub-modules. These sub-modules can be loaded separately to provide more control.
The core module still provides the toplevel `Wx` namespace and all classes and constants declared in that namespace.
All other modules add to that (and **all** require the core module).

# Loading and Naming scopes

The *old* **all-in-one** approach in still supported with the wxRuby project. Using

```ruby
require 'wx'
```

will load all wxRuby API modules and make all classes and constants available from the `Wx` toplevel module. This
*global* naming scope approach does **not** extend to class or module methods (including dialog *functors*; see
[[here|User-Guide-:-Dialogs]] for more information).

The *new* sub-module approach however allows for loading only part(s) of the wxRuby library like:

```ruby
require 'wx/core' # load wxRuby core Wx module
require 'wx/grid' # load wxRuby Wx::GRID module - provides Grid control
require 'wx/rtc'  # load wxRuby Wx::RTC module - provides RichText control 
```

However, when loading the library like this scoping rules change by default. Specifically the constants and classes
from the loaded sub-modules will **not** be accessible from the `Wx` scope anymore (like `Wx::Grid`) but must instead be
explicitly scoped from the sub-module (like `Wx::GRID::Grid`).

It is possible to revert the 'global scope' resolution behaviour by setting the toplevel constant `WX_GLOBAL_CONSTANTS` to
`true` before the require statements like:

```ruby
WX_GLOBAL_CONSTANTS=true
require 'wx/core' # load wxRuby core Wx module
require 'wx/grid' # load wxRuby Wx::GRID module - provides Grid control
require 'wx/rtc'  # load wxRuby Wx::RTC module - provides RichText control 
```

# The Modules

Currently the following modules have been implemented.

## Core

The core wxRuby package providing the toplevel [Wx](https://mcorino.github.io/wxRuby3/Wx.html) module.
This package includes basic classes like:

- [Wx::Object](https://mcorino.github.io/wxRuby3/Wx/Object.html)
- [Wx::EvtHandler](https://mcorino.github.io/wxRuby3/Wx/EvtHandler.html)
- [Wx::Event](https://mcorino.github.io/wxRuby3/Wx/Event.html)
- [Wx::CommandEvent](https://mcorino.github.io/wxRuby3/Wx/CommandEvent.html)
- [Wx::App](https://mcorino.github.io/wxRuby3/Wx/App.html)
- [Wx::Window](https://mcorino.github.io/wxRuby3/Wx/Window.html)
- [Wx::NonOwnedWindow](https://mcorino.github.io/wxRuby3/Wx/NonOwnedWindow.html)
- [Wx::TopLevelWindow](https://mcorino.github.io/wxRuby3/Wx/TopLevelWindow.html)
- [Wx::Frame](https://mcorino.github.io/wxRuby3/Wx/Frame.html)
- [Wx::Dialog](https://mcorino.github.io/wxRuby3/Wx/Dialog.html)
- [Wx::Control](https://mcorino.github.io/wxRuby3/Wx/Control.html)
- [Wx::DC](https://mcorino.github.io/wxRuby3/Wx/DC.html)
- [Wx::Size](https://mcorino.github.io/wxRuby3/Wx/Size.html)
- [Wx::Point](https://mcorino.github.io/wxRuby3/Wx/Point.html)
- [Wx::Rect](https://mcorino.github.io/wxRuby3/Wx/Rect.html)
- [Wx::Colour](https://mcorino.github.io/wxRuby3/Wx/Colour.html)
- [Wx::Font](https://mcorino.github.io/wxRuby3/Wx/Font.html)

as well as most common window classes, control/widget classes, event classes, constant and enum definitions
and global functions not part of any of the other packages.

## AUI - Advanced User Interface controls and related classes

The wxRuby AUI package providing the [Wx::AUI](https://mcorino.github.io/wxRuby3/Wx/AUI.html) module.
This package includes all classes, constants and enum definitions that are considered part of the
wxWidgets AUI framework like:

- [Wx::AUI::AuiManager](https://mcorino.github.io/wxRuby3/Wx/AUI/AuiManager.html)
- [Wx::AUI::AuiMDIParentFrame](https://mcorino.github.io/wxRuby3/Wx/AUI/AuiMDIParentFrame.html)
- [Wx::AUI::AuiMDIChildFrame](https://mcorino.github.io/wxRuby3/Wx/AUI/AuiMDIChildFrame.html)
- [Wx::AUI::AuiMDIClientWindow](https://mcorino.github.io/wxRuby3/Wx/AUI/AuiMDIClientWindow.html)
- etc

## GRID - Grid control and related classes

The wxRuby GRID package providing the [Wx::GRID](https://mcorino.github.io/wxRuby3/Wx/GRID.html) module.
This package includes all classes, constants and enum definitions that are associated with the
wxWidgets wxGrid control like:

- [Wx::GRID::Grid](https://mcorino.github.io/wxRuby3/Wx/GRID/Grid.html)
- [Wx::GRID::GridTableBase](https://mcorino.github.io/wxRuby3/Wx/GRID/GridTableBase.html)
- [Wx::GRID::GridCellEditor](https://mcorino.github.io/wxRuby3/Wx/GRID/GridCellEditor.html)
- [Wx::GRID::GridCellRenderer](https://mcorino.github.io/wxRuby3/Wx/GRID/GridCellRenderer.html)
- [Wx::GRID::GridEvent](https://mcorino.github.io/wxRuby3/Wx/GRID/GridEvent.html)
- etc

## HTML - Html framework classes

The wxRuby HTML package providing the [Wx::HTML](https://mcorino.github.io/wxRuby3/Wx/HTML.html) module.
This package includes all classes, constants and enum definitions that are considered part of the
wxWidgets Html framework like:

- [Wx::HTML::HtmlWindow](https://mcorino.github.io/wxRuby3/Wx/HTML/HtmlWindow.html)
- [Wx::HTML::HtmlHelpWindow](https://mcorino.github.io/wxRuby3/Wx/HTML/HtmlHelpWindow.html)
- [Wx::HTML::HtmlPrintout](https://mcorino.github.io/wxRuby3/Wx/HTML/HtmlPrintout.html)
- [Wx::HTML::HtmlHelpController](https://mcorino.github.io/wxRuby3/Wx/HTML/HtmlHelpController.html)
- [Wx::HTML::HtmlListBox](https://mcorino.github.io/wxRuby3/Wx/HTML/HtmlListBox.html)
- etc

## PG - PropertyGrid control and related classes

The wxRuby PG package providing the [Wx::PG](https://mcorino.github.io/wxRuby3/Wx/PG.html) module.
This package includes all classes, constants and enum definitions that are associated with the
wxWidgets wxPropertyGrid control like:

- [Wx::PG::PropertyGrid](https://mcorino.github.io/wxRuby3/Wx/PG/PropertyGrid.html)
- [Wx::PG::PropertyGridManager](https://mcorino.github.io/wxRuby3/Wx/PG/PropertyGridManager.html)
- [Wx::PG::PGCell](https://mcorino.github.io/wxRuby3/Wx/PG/PGCell.html)
- [Wx::PG::PGProperty](https://mcorino.github.io/wxRuby3/Wx/PG/PGProperty.html)
- [Wx::PG::PropertyGridEvent](https://mcorino.github.io/wxRuby3/Wx/PG/PropertyGridEvent.html)
- etc

## PRT - Printing framework classes

The wxRuby PRT package providing the [Wx::PRT](https://mcorino.github.io/wxRuby3/Wx/PRT.html) module.
This package includes all classes, constants and enum definitions that are considered part of the
wxWidgets Printing framework like:

- [Wx::PRT::PreviewFrame](https://mcorino.github.io/wxRuby3/Wx/PRT/PreviewFrame.html)
- [Wx::PRT::Printer](https://mcorino.github.io/wxRuby3/Wx/PRT/Printer.html)
- [Wx::PRT::PrinterDC](https://mcorino.github.io/wxRuby3/Wx/PRT/PrinterDC.html)
- [Wx::PRT::PrintDialog](https://mcorino.github.io/wxRuby3/Wx/PRT/PrintDialog.html)
- etc

## RBN - Ribbon framework classes

The wxRuby RBN package providing the [Wx::RBN](https://mcorino.github.io/wxRuby3/Wx/RBN.html) module.
This package includes all classes, constants and enum definitions that are considered part of the
wxWidgets Ribbon framework like:

- [Wx::RBN::RibbonControl](https://mcorino.github.io/wxRuby3/Wx/RBN/RibbonControl.html)
- [Wx::RBN::RibbonGallery](https://mcorino.github.io/wxRuby3/Wx/RBN/RibbonGallery.html)
- [Wx::RBN::RibbonPanel](https://mcorino.github.io/wxRuby3/Wx/RBN/RibbonPanel.html)
- [Wx::RBN::RibbonPage](https://mcorino.github.io/wxRuby3/Wx/RBN/RibbonPage.html)
- [Wx::RBN::RibbonBar](https://mcorino.github.io/wxRuby3/Wx/RBN/RibbonBar.html)
- etc

## RTC - RichText control and related classes

The wxRuby RTC package providing the [Wx::RTC](https://mcorino.github.io/wxRuby3/Wx/RTC.html) module.
This package includes all classes, constants and enum definitions that are associated with the
wxWidgets wxRichTextCtrl control like:

- [Wx::RTC::RichTextCtrl](https://mcorino.github.io/wxRuby3/Wx/RTC/RichTextCtrl.html)
- [Wx::RTC::RichTextEvent](https://mcorino.github.io/wxRuby3/Wx/RTC/RichTextEvent.html)
- [Wx::RTC::RichTextBuffer](https://mcorino.github.io/wxRuby3/Wx/RTC/RichTextBuffer.html)
- etc

## STC - StyledText control and related classes

The wxRuby STC package providing the [Wx::STC](https://mcorino.github.io/wxRuby3/Wx/STC.html) module.
This package includes all classes, constants and enum definitions that are associated with the
wxWidgets wxStyledTextCtrl control (Scintilla integration) like:

- [Wx::STC::StyledTextCtrl](https://mcorino.github.io/wxRuby3/Wx/STC/StyledTextCtrl.html)
- [Wx::STC::StyledTextEvent](https://mcorino.github.io/wxRuby3/Wx/STC/StyledTextEvent.html)

# Feature dependencies

Availability of wxRuby packages is controlled by the wxWidget feature switches. The default build options will
include all platform supported features but in case of building wxRuby for customized wxWidgets builds the wxRuby
build procedures will take the wxWidgets settings into account.

If for instance wxWidgets was built without Html support (using the configure `--disable-html` switch) the wxRuby
HTML package will not be available as well.
This behavior is controlled by the `wxUSE_xxx` macros that wxRuby extracts from the wxWidgets `wx/setup.h` file.
