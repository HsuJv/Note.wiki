
# Config vscode for c/c++ developer
<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=ture} -->

<!-- code_chunk_output -->

1. [Config vscode for c/c++ developer](#config-vscode-for-cc-developer)
2. [Extension: Settings Sync](#extension-settings-sync)
3. [Extension: C/C++](#extension-cc)
4. [Extension: C++ Intellisense](#extension-c-intellisense)
5. [Extension: GitLens](#extension-gitlens)
6. [Extension: Bookmarks](#extension-bookmarks)
7. [Extension: Remote-SSH(insiders only)](#extension-remote-sshinsiders-only)
8. [Extension: Visual Studio Keymap](#extension-visual-studio-keymap)

<!-- /code_chunk_output -->

+ Config:
    1. "search.followSymlinks": false, // close the default symbol searh of vscode
    1. "editor.wordWrap": "on", // auto line wrap
    1. "editor.mouseWheelZoom": true, // use ctrl + mousewheel to zoom up and down
    1. "editor.minimap.enabled": false, // a general view of code
    1. "files.autoSave": "off",
    1. "files.eol": "\n",
    1. "search.exclude" and "files.exclude", there's a template to exclude file that not need :

        ```json
        "files.exclude": {
            "**/.git": true,
            "**/.svn": true,
            "**/*.hg": true,
            "**/CVS": true,
            "**/*.DS_Store": true,
            "**/*.eng": true,
            "**/*.o": true,
            "**/*.lo": true,
            "**/*.i": true,
            "**/*.s": true,
            "**/GPATH": true,
            "**/GRTAGS": true,
            "**/GTAGS": true,
            "**/GSYMS": true,
            "**/*.user": true,
            "**/debug": true,
            "**/release": true,
            "**/Debug": true,
            "**/Release": true,
            "**/*.exe": true,
            "**/*.dll": true,
            "**/*.stash": true,
            "**/*.bat": true,
            "**/*.cmd": true,
            "**/*cache": true,
            "**/*.sdf": true,
            "**/*.suo": true,
            "**/Win32": true,
            "**/ipch": true,
            "**/x64": true,
            "**/GeneratedFiles": true,
            "**/*.db": true,
        },
        "search.exclude": {
            "**/.git": true,
            "**/.svn": true,
            "**/*.hg": true,
            "**/CVS": true,
            "**/*.DS_Store": true,
            "**/*.eng": true,
            "**/*.o": true,
            "**/*.lo": true,
            "**/*.i": true,
            "**/*.s": true,
            "**/GPATH": true,
            "**/GRTAGS": true,
            "**/GTAGS": true,
            "**/GSYMS": true,
            "**/*.user": true,
            "**/Makefile*": true,
            "**/debug": true,
            "**/release": true,
            "**/Debug": true,
            "**/Release": true,
            "**/*.exe": true,
            "**/*.dll": true,
            "**/*.stash": true,
            "**/*.bat": true,
            "**/*.cmd": true,
            "**/*cache": true,
            "**/*.sdf": true,
            "**/*.suo": true,
            "**/Win32": true,
            "**/ipch": true,
            "**/x64": true,
            "**/GeneratedFiles": true,
            "**/*.db": true,
        }
        ```

# Extension: Settings Sync

+ This extension is used to upload your settings to Glist Repositories
    + Requirment: A github account

+ Config
    + Press `Ctrl` + `Alt` + `P` and enter "Preferences: Open Keyboard shortcuts".
    + Set the shortcuts of lines:
        1. `Sync: Update/Update Settings`
        1. `Sync: Download Settings`
    + Login your github account:
        1. Settings -> Developer settings -> Personal access tokens
        1. Generate a new token, with the gist box checked.
        1. Remember the token.
    + Upload settings:
        1. Press `Ctrl` + `Alt` + `P`, and enter "Sync: Update/Update Settings"
        or use the shortcut configured before.
        1. enter the token before (Only the first time)
        1. A gist id will generate at Output window, remember it
    + Sync settings:
        1. Press `Ctrl` + `Alt` + `P`, and enter "Sync: Download Settings" or use the shortcut configured before.
        1. Enter your github token and gist id by hint (Only the first time)
    + Update settings:
        1. Press `Ctrl` + `Alt` + `P`, and enter "Sync: Update/Update Settings" or use the shortcut configured before.

# Extension: C/C++

+ Must have for C/C++ developer

+ C/C++ IntelliSense, debugging, and code browsing. (Microsoft version)

+ Config:
    + Press `Ctrl` + `Alt` + `P` and enter "Preferences: Open Settings(JSON)",
    + Add config:
        1. "C_Cpp.default.cStandard": "c99"
        1. "C_Cpp.clang_format_fallbackStyle": "{ BasedOnStyle: Google, IndentWidth: 4 }"

+ Usage:
    + Press `Ctrl` + `Alt` + `P` and enter "C/C++: Edit Configurations(JSON)"
    + This will generate a c_cpp_properties.json file in .vscode/, add `"/usr/local/include/**", "/usr/include/**"` to "includePath"

# Extension: C++ Intellisense

+ C/C++ Intellisense with the help of GNU Global tags

+ Required:
    + Windows:
        1. Binary files of [GNU tags](http://adoxa.altervista.org/global/)
    + Linux:
        1. For basic using: [GNU tags](https://www.gnu.org/software/global/download.html)
        1. For best using: [GNU tags](https://www.gnu.org/software/global/download.html), [Gperf](https://www.gnu.org/software/gperf/), [libtool](https://ftp.gnu.org/gnu/libtool/)

+ Installation of Gtags:
    + Widows:
        1. Decompress the download zip
        1. Add the ./bin fold to PATH
    + Linux:
        1. mkdir -p ~/some/user/path/bin
        1. add ~/some/user/path/bin to PATH
        1. cd libtool, configure --prefix=~/some/user/path, make and install
        1. cd gpref, configure --prefix=~/some/user/path, make and install
        1. cd gtags, sh reconf.sh, configure --prefix=~/some/user/path, make and install

+ Config:
    + Press `Ctrl` + `Alt` + `P` and enter "Preferences: Open Settings(JSON)",
    + Add config:
        1. "codegnuglobal.executable": "global"
        1. **NOTE: this means vscode will excute global searched from env path, if you didn't add the ./bin to PATH, an absolute path is needed.**
    + Press `Ctrl` + `Alt` + `P` and enter "Preferences: Open Keyboard shortcuts".
    + Set the shortcuts of lines:
        1. `Go to Definition`
        1. `Go to Implementation`
        1. `Peek References`
        1. **NOTE: Without the prefix of C/C++**

+ Usage:
    + Windows:
        + Press `Ctrl` + `Shift` + `C`
        + run command `gtags`
    + Linux:
        + cd /project/root/path
        + gtags
    + For those remote users:
        + gtags neet to be installed in the server rather than local.

# Extension: GitLens

+ Supercharge the Git capabilities built into Visual Studio Code

# Extension: Bookmarks

+ Mark lines and jump to them

+ Config:
    + Press `Ctrl` + `Alt` + `P` and enter "Preferences: Open Keyboard shortcuts".
    + Set the shortcuts of lines:
        1. `bookmarks.toggle`
        1. `bookmarks.jumpToPreviouse`
        1. `bookmarks.jumpToNext`

# Extension: Remote-SSH(insiders only)

+ Open any folder on a remote machine using SSH and take advantage of VS Code's full feature set.

+ By default, it will read the config from your file: ~/.ssh/config. (for details, see [SSH Documentation/Config](https://www.ssh.com/ssh/config/))

+ Usage:
    + Press `Ctrl` + `Alt` + `P` and enter "Remote SSH: Connect to Host".
    + Select a host configured in ssh config.

# Extension: Visual Studio Keymap

+ Auto set a keymap set which the same as visual studio.

+ Similar extensions are: Atom Keymap, Sublime Text Keymap and Settings Importer. Vim Keymap and so on. (for details, seach with key word "keymap" and extension shop)
