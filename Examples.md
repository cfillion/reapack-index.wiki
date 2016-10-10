1. [ReaScript](#reascript)
  1. [Syntax 1](#syntax-1)
  2. [Syntax 2](#syntax-2)
  3. [Bundle additional files](#bundle-additional-files)
  4. [Multiple user-callable scripts](#multiple-user-callable-scripts)
  5. [Hide from the action list](#hide-from-the-action-list)
2. [Effect](#effect)
3. [Extension](#extension)
4. [Theme](#theme)
5. [Misc. Data](#misc-data)

## ReaScript

MIDI Editor/Script Name.lua

### Syntax 1

(Note that only `@version` is required)

```lua
-- @description Display name/short description
-- @version 1.0
-- @author John Doe
-- @about
--   # Your Package Title
--   Longer description/documentation for this package in *markdown*.
-- @changelog
--   + Initial release

reaper.ShowMessageBox("Hello World", "Script code here", 0)
```

### Syntax 2

```lua
--[[
 * ReaScript Name: Display name/short description
 * Version: 1.0
 * Author: John Doe
 * About:
 *   Longer description/documentation for this package in *markdown*.
--]]

--[[
 Changelog:
 * v1.0
    + Initial release
--]]

reaper.ShowMessageBox("Hello World", "Script code here", 0)
```

### Bundle additional files

Add `@noindex` or `NoIndex: true` at the top of Library_File.lua and User_Callable_File.lua to prevent them from being also indexed.

```lua
-- @version 1.0
-- @provides
--   Library_File.lua
--   A Sub Directory/*.png
--   [main] User_Callable_File.lua

reaper.ShowMessageBox("Hello World", "Script code here", 0)
```

### Multiple user-callable scripts

This will create a package containing two files without including itself (because of `@metapackage`):
```
@metapackage
@version 1.0
@provides
  [main] User_Callable_File1.lua
  [main] User_Callable_File2.lua
```

### Hide from the action list

```lua
-- @version 1.0
-- @provides [nomain] .

function LibraryFunction()
end
```

## Effect

Utility/Effect Name.jsfx

```cpp
version: 1.0.5
desc: Display name/short description
author: John Doe
about:
  # Your Package Title
  Longer description and documentation for this package in *markdown*.
changelog:
  - Added super cool feature XYZ
  - Removed unused triggers

@init

@slider

@block

@sample
```

## Extension

Extensions/Brain Interface.ext

```
@description Display name/short description
@version 1.0.5
@author John Doe
@about
  # Your Package Title
  Longer description/documentation for this package in *markdown*.
@changelog
  - Added super cool feature XYZ
  - Removed unused triggers
@provides
   [darwin] reaper_braininterface.dylib http://example.com/download/$version/$path
   [windows] reaper_braininterface.dll http://example.com/download/$version/$path
```

## Theme

Mods/Default_4.0 + width.theme

```
@description Default v4.0 theme + width knob
@version 1.0
@author John Doe
@links
  Forum Thread http://forum.cockos.com/showthread.php?t=175565
@screenshots
  Arrange Window https://i.imgur.com/niDeNll.png
  MIDI Editor https://i.imgur.com/cixprJ7.png
@provides Default_4.0_width.ReaperThemeZip http://stash.reaper.fm/27310/$path
```

## Misc. Data

Utility/Chord Names.data

```
@description Display name/short description
@version 1.0.5
@author John Doe
@provides Some Directory/*.txt
```