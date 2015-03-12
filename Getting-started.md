# Getting help

Check out the [wiki docs](https://github.com/jairideout/Keemei/wiki). If your issue isn't resolved, hop on [Gitter](https://gitter.im/jairideout/Keemei) or post an issue on the [issue tracker](https://github.com/jairideout/Keemei/issues).

# Installing

Once an initial public release is published, Keemei will be installable as a [Google Sheets add-on](https://developers.google.com/apps-script/add-ons/). Further instructions will be provided at that time.

# Usage

## Warning: please read!

Keemei shows validation status by modifying cell background colors and notes. If you use Keemei, **you will lose ALL existing cell background colors and notes in the active sheet.**

## Validating
Once Keemei is installed to your Google Sheet, you can validate the metadata stored in the active sheet through the following menus:

`Add-ons` -> `Keemei` -> `Validate QIIME mapping file format (versions 0.92 - 1.9.x)`

Valid cells will be colored green, cells with warnings will be colored yellow, and cells with errors will be colored red. Hover your mouse over a cell with a warning or error to see the reason(s) why the cell is invalid.

## Resetting

To clear the validation status, resetting cell background colors to white and clearing notes, click:

`Add-ons` -> `Keemei` -> `Clear validation status`