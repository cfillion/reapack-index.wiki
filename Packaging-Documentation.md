This indexer uses metadata found at the start of the files to generate a
package database for ReaPack. The category column shown in REAPER (eg. MIDI Editor, Envelopes, Items Editing) is extracted from the directory where the package is located. Packages found at the root of the repository are *not* indexed.

## File Structure

/Category/Optional Sub Categories/Package Name.type

```
Header with metadata
Blank Line
Code here, if applicable
```

### Package type by extension:

- `.lua`, `.eel`, `.py`: ReaScripts
- `.jsfx`: JS effects
- `.ext`: Native extensions (all included files must be explicitely defined)
- `.data`: Miscellaneous data (installed in REAPER's "Data" directory)
- `.theme`: REAPER color theme package

See [[Examples]] for examples of typical packages for all types.

## Metadata

[`@version`](#version) is the only mandatory tag. Both supported syntaxes `@tag_name value` and `tag name: value` are equivalent. Tag names are not case sensitive. Indentation and decoration format (eg. comment syntax) must remain the same in each line of a multiline value.

1. [Package Tags](#package-tags)
  - [`@about`](#about)
  - [`@description`](#description)
  - [`@donation`](#donation)
  - [`@link`](#link)
  - [`@noindex`](#noindex)
  - [`@screenshot`](#screenshot)
  - [`@version`](#version)
2. [Version Tags](#version-tags)
  - [`@author`](#author)
  - [`@changelog`](#changelog)
  - [`@metapackage`](#metapackage)
  - [`@provides`](#provides)

### Package Tags

These tags affects an entire package. Changes to any of those tags are
applied immediately and may affect released versions.

#### @about

Sets the documentation for this package in markdown format (using the [commonmark spec](http://commonmark.org/)). Added in v1.1.

Online tool to preview how the contents is be rendered: http://try.commonmark.org/.

```
@about
  # Header Line

  Hello *World*
  [This is a link](https://google.com)

About:
  - Bullet list item 1
  - Bullet list item 2
```

#### @description

Changes the display name of this package. Should be similar to the file name for easy access. Added in v1.1.

Aliases: `desc`, `ReaScript Name`, `JSFX Name`, `Theme Name` and `Extension Name`

```
@description What your script does

ReaScript Name: What your script does
```

#### @donation

Sets donation links for your package. See [`@link`](#link) for usage examples. Added in v1.1.

See also: [`@link`](#link) and [`@screenshot`](#screenshot)

#### @link

Sets one or more website links. They are displayed in the about window for your package in ReaPack. Added in v1.1.

Aliases: `links` and `website`
See also: [`@donation`](#donation) and [`@screenshot`](#screenshot)

```
@links
  Forum Thread http://forum.cockos.com/showthread.php?t=169127
  GitHub repository https://github.com/cfillion/reapack-index

Link: http://unlabelled/link
```

#### @noindex

Disable indexing for this file. Use this in files that
have a file type that is normally considered as a package ([see here](#package-type-by-extension)) but should not be distributed alone (such as a library ReaScript file).

```
@noindex

NoIndex: true
```

#### @screenshot

Sets one or more screenshot links. See [`@link`](#link) for usage examples. Added in v1.1.

Alias: `screenshots`
See also: [`@donation`](#donation) and [`@link`](#link)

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

Syntax 1 and 2 is changelog for the current version only. Syntax 3 is a special case and can be found anywhere in the file.

```
@changelog
  Documented the metadata syntax
  Added support for deleted scripts

Changelog:
  Added an alternate syntax for metadata tags

/**
 * Changelog:
 * v1.0 (2015-11-28)
  + Initial Release
 * v1.1 (2015-12-22)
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

Manage the files included in the package. Wildcards are supported. Each line can optionally have a download url pattern and a space-separated list of options in brackets.

```
@provides
  Images/background.png
  Images/fader_*.png

Provides: [data] unicode.dat

@provides
  [windows] reaper_extension.dll http://mysite.com/download/$version/$path
  [darwin jsfx] Ultimate Limiter.jsfx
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

Action List options (only effective on script files):
- `main`: Add this file to the Action List and auto-detect the section from the package's top-level directory name. (Currently only MIDI Editor is detected)
- `main=comma-separated,list`: Specify in which section(s) the script should be registered in. Possible values are `main` and `midi_editor`. Added in v1.1.
- `nomain`: Do not add to the Action List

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