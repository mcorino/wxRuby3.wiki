# About

![logo](assets/logo-about.png)

## What is wxRuby3?

**wxRuby3** is a (mostly) native extension library for Ruby based on the mature wxWidgets GUI toolkit for C++
providing a framework to create cross-platform GUI applications with Ruby. It uses native widgets wherever possible to
achieve GUI applications with the correct look, feel and behaviour on Windows, OSX and Linux.<br>
**wxRuby3** aims to provide a comprehensive solution to developing professional-standard desktop applications in Ruby.

## What platforms are supported?

Currently the following platforms are supported.

| Platform                                                                                                                           | Ruby version(s)                                     | wxWidgets version(s) |
|------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------|----------------------|
| Windows 10 (tested)<br>(most likely also Windows 11)                                                                               | Ruby >= 2.5<br>(RubyInstaller MSYS2-DevKit)         | wxWidgets >= 3.2     |
| Linux (tested; all major AMD64 and ARM64 distributions: Ubuntu, Debian, Fedora, OpenSuSE and ArchLinux)<br>(most likely also i686) | Ruby >= 2.5                                         | wxWidgets >= 3.2     |
| MacOS >= 10.10 using Cocoa (tested on AMD64 and ARM64 M1/M2 Chip)                                                                  | Ruby >= 2.5 (MacPorts, Homebrew, ruby-install, RVM) | wxWidgets >= 3.2     |


## How is wxRuby3 licensed?

wxRuby3 is free and open-source. It is distributed under the liberal
MIT licence which is compatible with both free and commercial development.
See the [LICENSE](https://github.com/mcorino/wxRuby3/blob/master/LICENSE) document for more details.


## How to get wxRuby3

**wxRuby3** is distributed as a Ruby gem on [RubyGems](https://rubygems.org) and can be installed with the command:

```shell
gem install wxruby3
```

This gem can also be downloaded from the release assets on [Github](https://github.com/mcorino/wxRuby3/releases) in which case installing the gem could be
achieved with:

```shell
gem install /local/path/to/downloaded/gem
```

For more information concerning post-install procedures, prebuilt binaries and/or install options see the
[INSTALL](https://github.com/mcorino/wxRuby3/blob/master/INSTALL.md) document.

## How to use wxRuby3

**wxRuby3** is very easy to use. The following code snippet for example

```ruby
require 'wx'

Wx::App.run do
  Wx::Frame.new(nil, title: 'Hello world!').show
end
```

would display the following rudimentary Ruby GUI applications on Windows, MacOSX and Linux (GTK):

[[assets/hello_world_combi.png]]

For all details concerning the various ins and outs of the wxRuby3 framework be sure to carefully read the
[[User Guide|User-Guide-:-Introduction]].

Details concerning all available classes and methods can be found in the [Reference documentation](https://mcorino.github.io/wxRuby3). 

# History

wxRuby 0.6.0 was the last in a series of releases developed using a
different approach in the early days of wxRuby. Work on this series
stopped in early 2005, in favour of what became wxRuby 2.0. This project
in turn stopped being supported in 2013.
Several years of development have passed for wxWidgets and Ruby respectively,
improving code quality, adding new classes and new language features.
In 2022 I finally found the time and the inspiration to pick up this project
with the idea of reviving it to build some applications I had in mind.<br>
**wxRuby3** intends to provide Ruby interfaces for all relevant (!) wxWidget
classes of the latest version 3.2 and beyond.
Building on the experiences of the previous wxRuby(2) developments as well
as the wxPython Phoenix project it is expected to provide a better and more
maintainable solution.
