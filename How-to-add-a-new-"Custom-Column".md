_**WORK IN PROGRESS....**_

Thunderbird source browser: [http://lxr.mozilla.org/comm-central/](http://lxr.mozilla.org/comm-central/)

To add a new custom column these files must be modified:
* `mzcw-settings.xul` to add the new option in the addon settings.
* `prefs.js` to add the new default setting.
* `mzcw-customcolumns.js` to add the new handler functions.
* `mzcw-prefobserver.js` to add the new prefs observer.
* `mzcw-overlay.js` to initialize what is needed with the new column.

### mzcw-settings.xul
_work in progress..._

### prefs.js
Add a line lithe this one:

`pref("extensions.ColumnsWizard.CustCols.COLNAME", false);`

Where `COLNAME` is the new custom column internal name.

### mzcw-customcolumns.js
_work in progress..._

### mzcw-prefobserver.js
_work in progress..._

### mzcw-overlay.js
_work in progress..._