Welcome to the reapack-index wiki! **reapack-index** is a package indexer for git-based ReaPack repositories. This software is intended to be used by repository maintainers and package developers owning a repository.

## Getting started

Start by opening a command prompt:

- On Windows: Type "cmd.exe" in the start menu and hit the Return key
- On OS X: Open Terminal.app from the directory /Applications/Utilities/

Then navigate to your repository with the following command:

```sh
# Mac OS X:
cd /path/to/your/repository

# Windows:
cd C:\Path\To\Your\Repository
```

Good! Let's start by testing your repository to see if it can be indexed as it is:

```sh
reapack-index --check
```

If everything goes well, you should see this output with each dot representing a package:

```
................................................................................
........

Finished checks for 88 packages with 0 failures
```

If you see a different output containg 'F' and errors, fix them and commit before continuing. See [Making packages](#making-packages).

Now let's create the index file which will tell ReaPack how it should install your work:

```sh
reapack-index --name 'FooBar Scripts'
```

All done!

## Making packages

A package is a text file in a subdirectory (representing the category shown in ReaPack), with the following content:

```
Header, with metadata for ReaPack
Blank Line
ReaScript/JSFX code here
```

Example of a typical lua ReaScript package:

```lua
-- @version 1.0
-- @author John Doe
-- @changelog
--   Initial release

reaper.ShowMessageBox("Hello World", "Write the code here", 0)
```

The package syntax is detailed in [[Packaging Documentation]].

## Updating the index

To add new commited packages to the index, run `reapack-index` without any argument:

```sh
reapack-index
```

If you wish to **alter a released version** (eg. to fix a mistake), commit your changes then run:

```sh
reapack-index --amend
```

## Filling the about section

ReaPack can display a formatted description of your repository and additional links.  
This uses the RTF format internally, which can be opened and edited in WYSIWYG software
like Microsoft Office or Textedit.app. The indexer also supports conversion from many
other formats (like Markdown) if [Pandoc](http://pandoc.org/) is installed on your computer.

To put your README.md file in the about dialog, run this command:

```sh
reapack-index --about=README.md
```

You can export the generated RTF file and open it with a specialized editor:

```sh
reapack-index --dump-about > about_dumped.rtf
# open about_dumped.rtf in your favorite editor
# then after saving your changes, import it back:
reapack-index --about=about_dumped.rtf
# you may delete about_dumped.rtf at this point
```

Adding or editing links:

```sh
reapack-index --link 'http://example.com'
reapack-index --link 'Link Label=http://example.com/page.html'
reapack-index --donation-link 'http://example.com'
```

Removing links:

```sh
reapack-index --link '-http://example.com'
reapack-index --donation-link '-Link Label'
```

## Resources

- [Batch header converter script](https://gist.github.com/cfillion/6d99012e7eb971fdf937)
- [.travis.yml for Travis CI](https://gist.github.com/cfillion/72271f1e99ed35017eda)
