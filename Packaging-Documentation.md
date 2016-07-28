This indexer uses metadata found at the start of the files to generate a
package database for ReaPack. The category column shown in REAPER (eg. MIDI Editor, Envelopes, Items Editing) is extracted from the directory where the package is located. Packages found at the root of the repository are *not* indexed.

## File Structure

/Category/Optional Sub Categories/Package Name.type

```
Header with metadata
Blank Line
ReaScript/JSFX code here
```

Example of a typical lua ReaScript package:

### Syntax 1
```lua
-- @description Short description of what this script does
-- @version 1.0
-- @author John Doe
-- @about
--   Longer description and documentation for this package in *markdown*.
-- @changelog
--   Initial release

reaper.ShowMessageBox("Hello World", "Script code here", 0)
```

### Syntax 2

```lua
--[[
 * ReaScript Name: Short description of what this script does
 * Version: 1.0
 * Author: John Doe
 * About:
 *   Longer description and documentation for this package in *markdown*.
--]]

--[[
 Changelog:
 * v1.0
    + Initial release
--]]

reaper.ShowMessageBox("Hello World", "Script code here", 0)
```

### Package type by extension:

- `.lua`, `.eel`, `.py`: ReaScripts
- `.jsfx`: JS effects
- `.ext`: Native extensions (all included files must be explicitely defined)
- `.data`: Miscellaneous data (installed in REAPER's "Data" directory)

## Metadata

### Package Tags

These tags affects an entire package. Changes to any of those tags are
applied immediately and may affect released versions.

#### @noindex

Disable indexing for this file. Set this on included files that
should not be distributed alone.

```
@noindex

NoIndex: true
```

#### @version

The current package version. **This tag is mandatory.**
The value must contain at least one digit. Add letters to create a pre-release.

```
@version 1.0
@version 1.2pre3

Version: 0.2015.12.25
```

> **Note:** ReaPack versions are *not* decimal numbers. See [this post](http://forum.cockos.com/showpost.php?p=1707548&postcount=484) for more details.

### Version Tags

These tags are specific to a single package version. You may still edit them
after a release by running the indexer with the `--amend` option.

#### @author

```
@author cfillion

Author: Christian Fillion
```

#### @changelog

```
@changelog
  Documented the metadata syntax
  Added support for deleted scripts

Changelog:
  Added an alternate syntax for metadata tags

/**
 * Changelog:
 * v1.0 (2015-12-22)
  + Support Wordpress-like changelog syntax
 */
```

#### @metapackage

Whether to add the package file itself as a source. This tag is enabled by default for data packages and extensions.

```
@metapackage

MetaPackage: true
```

#### @provides

Add additional files to the package. This is also used to add platform restrictions
or set a custom download url (by default the download url is based on the "origin"
git remote).  These files will be installed/updated together with the package.

```
@provides
  Images/background.png
  Images/fader_*.png

Provides: [data] unicode.dat

@provides
  [windows] reaper_extension.dll http://mysite.com/download/$version/$path
  [darwin, jsfx] Ultimate Limiter.jsfx
```

Supported platforms:
- `windows`: All versions of Windows
- `win32`: Windows 32-bit
- `win64`: Windows 64-bit
- `darwin`: All versions of OS X
- `darwin32`: OS X 32-bit
- `darwin64`: OS X 64-bit

Supported types (overrides the package type):
- `script`, `lua`, `eel`, `py`
- `effect`, `jsfx`
- `extension`, `ext`
- `data`

Other options:
- `main`, `nomain`: whether this file should be registered in the Action List

The following variables will be interpolated if found in the URL:
- `$path`: The path of the file relative to the repository
- `$commit`: The hash of the commit being indexed or "master" if unavailable
- `$version`: The version of the package being indexed
- `$package`: The package being indexed (path relative to the repository)

Settings for the current package itself can be set either by using its file name or a dot:

```
-- this is a lua script named `hello_osx.lua`
-- @provides
--   [darwin] hello_osx.lua

-- @provides
--   [darwin] .
```