# Evergreen Properties

## Opening the Properties File

Evergreen properties are found in the `evergreen.properties` file within the
config directory. To open the properties file, do one of the following:

*   Select `Preferences` from the `Edit` drop-down menu, and then click on the
    `Open Properties File` button in the bottom-left corner of the popup window.
*   Select `Evergreen Config Workspace` from the `Workspace` drop-down menu,
    and then open the `evergreen.properties` file within the workspace that is
    created.


## Valid Properties

### Javadoc Properties

*   `java.advisor.doc` - Base URL of javadoc (default:
    http://java.sun.com/javase/6/docs/api/)
*   `java.advisor.classpath` - Semicolon-separated .jar file locations.
*   `java.advisor.doc` - Semicolon-separated javadoc locations.


### Miscellaneous

*   `indentation.allowGuessing` - Boolean: whether to allow Evergreen to guess
    each file's indentation level by processing its content, rather than using
    the configured value.
*   `default.margin` - Number of character widths after which to change the
    background to pale grey rather than white. Only applicable for fixed-width
    fonts.
*   `tags.findTagsTool` - Alternative binary for switching to a tag upon a
    click in the right-hand tags pane. Default is the `lib/scripts/find-tags.rb`
    script in the Evergreen directory.
*   `saveHook` - Program to run after a file is saved from Evergreen. The
    program will be run with the saved filename as argument.


### FileType-Specific

The following properties include the filetype in their name, to allow a property
to be set differently per language. For example, you might want an 80-char
margin for C++, but 100 chars for Java.

*   `<language>.margin` - Number of character widths after which to change the
    background to pale grey rather than white. Only applicable for fixed-width
    fonts. This property will override the `default.margin` property when set.
*   `<language>.lintChecker` - Program to run when the user selects the
    `Check For Lint` built-in tool. The program will be run with the filename as
    argument.


### Build Tools

Evergreen identifies which build tool to run based on the presence of
specifically-named files. For example, if it sees a file called `Makefile` it
will by default run `make --print-directory` when the build action is invoked.

Defaults are provided for files called `CMakeLists.txt`, `Makefile`, `build.xml`
and `meson.build`. If you're using another build system, or indeed if you wish
to override the default behaviour for any of the above, you can provide a
script to run by setting a property:

*   `build.<filename>` - The command to run when the build action is invoked,
    and `<filename>` is present in the directory (or in a parent directory).


## Languages

Several of the properties are language-specific. The following are the names
of the languages Evergreen supports:

<!---
Note: to regenerate this list, run the following, and paste the result over the
top of the following list. It'll work from the top-level 'jessies' dir which
contains the 'salma-hayek' library dir.

grep 'public static final FileType' salma-hayek/src/e/ptextarea/FileType.java \
    | perl -npe 's/^.*?"(.*?)",.*/*   \1/' | sort
--->

*   Assembler
*   Bash
*   C#
*   C++
*   Email
*   Go
*   Java
*   JavaScript
*   Make
*   Patch
*   Perl
*   PHP
*   Plain Text
*   Protocol Buffer
*   Python
*   Ruby
*   Rust
*   VHDL
*   XML
