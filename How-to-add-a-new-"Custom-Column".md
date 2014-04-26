_**WORK IN PROGRESS....**_

The word `COLNAME` is a placeholder for the new custom column internal name.

To add a new custom column these files must be modified:
* `mzcw-settings.xul` to add the new option in the addon settings.
* `prefs.js` to add the new default setting.
* `mzcw-customcolumns.js` to add the new handler functions.
* `mzcw-prefobserver.js` to add the new prefs observer.
* `mzcw-overlay.js` to initialize what is needed with the new column.

### mzcw-settings.xul
Under

`  <prefpane id="ColumnsWizard_PrefPane">`
    `<preferences>`

Add a code snippet like this:

`      <preference id="ColumnsWizard.CustCols.COLNAME"`
        `name="extensions.ColumnsWizard.CustCols.COLNAME"`
        `type="bool" />`

### prefs.js
Add a line like this one:

`pref("extensions.ColumnsWizard.CustCols.COLNAME", false);`


### mzcw-customcolumns.js
_work in progress..._

### mzcw-prefobserver.js
_work in progress..._

### mzcw-overlay.js
_work in progress..._


### Utility
Thunderbird source browser: [http://lxr.mozilla.org/comm-central/](http://lxr.mozilla.org/comm-central/)