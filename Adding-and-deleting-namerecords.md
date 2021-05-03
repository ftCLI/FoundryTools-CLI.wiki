## Adding namerecords
The `ftcli names` command allows, among the other things, to add and delete namerecords in one or more fonts.

To add a namerecord in both Macintosh and Windows tables:

    ftcli names setname -n nameID -s "String"

To add a namerecord in Macintosh platorm only:

    ftcli names setname -n nameID -s "String" -p mac

To add a namerecord in Microsoft platform only:

    ftcli names setname -n nameID -s "String" -p win

To add a nameredord in a language different tha English:

    ftcli names setname -n nameID -s "String" -l lang_string

Type ftcli `names langhelp` to print all the available language strings.

## Deleting namerecords
To delete a namerecord from both Macintosh and Windows tables:

    ftcli names delname -n nameID

To delete a namerecord form Macintosh platform:

    ftcli names delname -n nameID -p mac

To delete a namerecord form Windows platform:

    ftcli names delname -n nameID -p win


