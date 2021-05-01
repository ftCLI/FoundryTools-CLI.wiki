The `ftcli wizard` command helps to correctly compile the name table and set proper values for usWidthClass, usWeightClass, bold and italic bits.

The process requires a JSON configuration file and a CSV file that will be
used to fix the fonts. Both files can be automatically created and
eventually edited manually or using the integrated command line editor.

## The JSON configuration file.

The 'config.json' file contains the desired style names to pair with each
usWidthClass and usWeightClass values of the family, as well as the italic
literals:

    {
        "italics": ["It", "Italic"],
        
        "weights": {
            "250": ["Th", "Thin"],
            "275": ["ExLt", "ExtraLight"],
            "300": ["Lt", "Light"],
            "350": ["Bk", "Book"],
            "400": ["Rg", "Regular"],
            "500": ["Md", "Medium"],
            "600": ["SmBd", "SemiBold"],
            "700": ["Bd", "Bold"],
            "800": ["ExBd", "ExtraBold"],
            "850": ["Hvy", "Heavy"],
            "900": ["Blk", "Black"]
        },
            
        "widths": {
            "1": ["Cm", "Compressed"],
            "2": ["ExCn", "ExtraCondensed"],
            "3": ["Cn", "Condensed"],
            "4": ["Nr", "Narrow"],
            "5": ["Nor", "Normal"],
            "6": ["Wd", "Wide"],
            "7": ["Extd", "Extended"],
            "8": ["ExExtd", "ExtraExtended"],
            "9": ["Exp", "Expanded"]
        }
    }

Unless you have previously created a configuration file and want to reuse
it, you need to create a standard configuration file and eventually
customize it.

    ftcli wizard init-cfg INPUT_PATH

The above command will create a file named 'config.json' in the INPUT_PATH
folder (or parent folder if INPUT_PATH is a file).

Once created the configuration file, you may be in need to edit it according
to your needs.

    ftcli wizard edit-cfg CONFIG_FILE

Values contained in the configuration file will be used to fill the data.csv
file in the next steps.

Let's see an example:

    ftcli wizard init-cfg .\IBM-Plex-Sans

Will create a file named config.json in the IBM-Plex-Sans folder.

The json file can be edited manually or with the command line editor:

    ftcli wizard edit-cfg .\IBM-Plex-Mono\config.json

This will open the command line editor:

![edit-cfg](https://i.postimg.cc/fWfqKsRt/edit-cfg.png)

Available command are listed at the bottom:

    1: Edit weights
    2: Edit widths
    3: Edit italics
    r: Reset default values
    x: exit

For example, let's change the usWeightClass associated to the "Book" style form 350 (the default value) to 450:

![edit-widths](https://i.postimg.cc/wvCtyZS9/edit-widths.png)

In case the selected usWeightClass already is already present, the existing values values are proposed in square brackets, so just press enter if you want to leave something unchanged.

Changes have immediate effect:

![edited-widths](https://i.postimg.cc/vZTQyXNh/edited-widths.png)