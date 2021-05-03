Starting from the OTF files of IBM Plex Serif, we'll convert them to WOFF/WOFF2 format and create a CSS stylesheet for the use of fonts on the web.

Type `ftcli print list .` to give a quick look:

![print list](https://i.postimg.cc/QN0phWvT/list.png)

Let's create the webfonts in a subfolder named 'webfonts'

    ftcli wf compress . -o webfonts

![webfonts-compression](https://i.postimg.cc/3R8vQSwv/wf-compress.png)

The 'webfonts' folder didn't exist and has been created.

By default, both woff and woff2 files are created. To create woff files only:

    ftcli wf compress . -o webfonts -f woff

To create woff2 files only:

    ftcli wf compress . -o webfonts -f woff2

Now let's create the CSS:

    ftcli wf makecss webfonts

![makecss](https://i.postimg.cc/jdcqGx7Z/makecss.png)

The above command will create a file named 'fonts.css' in the 'webfonts' folder.

To create the CSS, the script parses all fonts and tries to guess the font-family value reading nameID 16 (or nameID1 as fallback if 16 is not present), while the font-weight is obtained reading the ['OS/2'].usWeightClass value. The script also checks if the fonts have the italic bits set, and in that case the font-style declaration will be 'italic'.

Here's the final CSS:

![css](https://i.postimg.cc/9Fs4xF5K/css.png)

Note: to avoid unpredictable behaviour, different weight styles must have a unique usWeightClass value.