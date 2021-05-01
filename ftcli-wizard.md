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
            ...
            "900": ["Blk, "Black"]
        },
    
        "widths": {
            "1": ["Cm", "Compressed"],
            "2": ["ExCn", "ExtraCondensed"],
            ...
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