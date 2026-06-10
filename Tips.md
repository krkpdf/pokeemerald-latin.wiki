## Building the ROM

To compile the ROM file, you will need a C compiler, Python 3, and various build tools. The simplest way to set up the required environment is by following the installation guide from the [Pokémon Emerald decompilation project](https://github.com/pret/pokeemerald/blob/master/INSTALL.md). Be sure to install the full decompilation project as instructed. Once completed, clone this repository using the following command:

``` sh
git clone https://github.com/krkpdf/pokemon-emerald-latin
```

## Project Structure

The recommended project structure is as follows:

```
Project Folder 
│___ pokemon-master-translated (renamed pokeemerald folder, will contain the translated product)
│___ pokemon-master-translated-marked (optional copy of pokemon-master-translated, will contain macronized variant)
│___ pokeemerald-latin
```

While you can rename and reorganize the folders, keep in mind that certain scripts (such as `make.sh` and `insert_text.py`) may need to be updated accordingly.

To quickly open WSL1 in the Windows mount (`/mnt/c`), run:

``` sh
wsl
```

Then, navigate to the project directory and execute:

``` sh
./make.sh
```

If you get the error `Failed to take /etc/passwd lock: Invalid argument` try the following command (source: [Stack Overflow](https://superuser.com/questions/1803992/getting-this-error-failed-to-take-etc-passwd-lock-invalid-argument)):

``` sh
sudo sed -i -e '/systemd-sysusers/s/\.conf$/.conf || true/' /var/lib/dpkg/info/*.postinst
```

If you encounter internet connectivity issues in WSL1, the following steps may help (source: [Stack Overflow](https://stackoverflow.com/questions/62314789/no-internet-connection-on-wsl-ubuntu-windows-subsystem-for-linux)):

``` sh
sudo rm /etc/resolv.conf
sudo bash -c 'echo "nameserver 8.8.8.8" > /etc/resolv.conf'
sudo bash -c 'echo "[network]" > /etc/wsl.conf'
sudo bash -c 'echo "generateResolvConf = false" >> /etc/wsl.conf'
sudo chattr +i /etc/resolv.conf
```

## Syntax

Only lines formatted as [line number]: "..." are considered valid. Comments can be added freely outside the quotation marks. However, the calc_progress script only processes the quoted text.

The line numbers correspond to those in the original decompilation project. At this time, translated text must maintain the same number of lines as the original.


## Line Length

Pokémon Emerald uses a custom font with varying character widths:

* Most characters: 6 pixels
* "," and ".": 3 pixels
* "!", " ", "i", and "l": 4 pixels
* "j" and "r": 5 pixels
* "\l" and "\p" (= down arrow): 8 pixels

The player's name can be up to 42 pixels long (equivalent to 7 characters).  

To ensure text fits within the speech box margins, use an editor with a font that closely matches this profile.

Keep in mind that each line should be less than ~208 pixels long. To use the Obsidian editor guidelines, implemented below, each string must begin at the 32nd pixel position. This is equivalent to a 4-digit number + ":" + " ".

## Editor

For project organization and navigation, Obsidian is recommended. The progress.md file can be used for quick reference and jumping to relevant sections.
Suggested Obsidian Plugins

    Advanced Tables – Enhances table functionality
    Hover Editor – Improves navigation (highly recommended)
    Unitade – Enables reading .txt and .json files

Additionally, the following CSS snippet improves readability in progress.md by adding guidelines for text formatting:

``` css
.markdown-source-view.mod-cm6 .cm-contentContainer::before {
    content: "";
    position: fixed;
    top: 0;
    bottom: 0;
    left: 45px; /* Adjust as needed */
    width: 315px; /* Adjust as needed */
    border-left: 1px dashed gray;
    border-right: 1px dotted gray;
}

/* Remove formatting and enforce your font */
.markdown-source-view:not(.is-live-preview) * {
    background: unset !important;
    color: unset !important;
    font-size: 1.4rem !important;
    font-weight: unset !important;
    font-family: "[your font]", monospace !important;
}

/* Reset borders applied by themes */
.markdown-source-view:not(.is-live-preview) *::after {
    border: unset !important;
}

/* Adjust heading margins */
h1, .markdown-rendered h1,
h2, .markdown-rendered h2,
h3, .markdown-rendered h3,
h4, .markdown-rendered h4,
h5, .markdown-rendered h5,
h6, .markdown-rendered h6 {
    margin-top: 10px;
    margin-bottom: 0px;
}

/* Standardize paragraph and list margins */
.markdown-rendered ul, .markdown-rendered ol,
p, .markdown-rendered p {
    margin-block-start: 0px;
    margin-block-end: 10px;
    margin-top: 0px;
    margin-bottom: 10px;
}

/* Indent headers for better structure */
.h_1, .h_2, .h_3, .h_4, .h_5, .h_6 {
    margin-left: 35px;
    margin-bottom: 20px;
}
```

## Command Line Tools

The following command is useful for locating in-game text within files:

``` sh
findstr /s /i /n /c:"[text to be searched]" *.*
```

Findstr Flags

    /m – Displays only file names containing a match
    /s – Searches in all subdirectories
    /i – Ignores case sensitivity
    /n – Prints the line number of each line that matches.
    /c:<string> – Treats the specified text as a literal search string


## Macronizer Installation

TBD