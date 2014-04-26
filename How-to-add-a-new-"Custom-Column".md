_**WORK IN PROGRESS....**_

The word `COLNAME` is a placeholder for the new custom column internal name.

To add a new custom column these files must be modified:
* `mzcw-settings.xul` to add the new option in the addon settings.
* `prefs.js` to add the new default setting.
* `mzcw-customcolumns.js` to add the new handler functions.
* `mzcw-prefobserver.js` to add the new prefs observer.
* `mzcw-overlay.js` to initialize what is needed with the new column.

Under the `en-US` locale folder:
* `overlay.properties` to add the needed text strings.
* `settings.dtd` to add the needed text strings.

### mzcw-settings.xul
Under

`  <prefpane id="ColumnsWizard_PrefPane">`
    `<preferences>`

Add a code snippet like this

`      <preference id="ColumnsWizard.CustCols.COLNAME"`
        `name="extensions.ColumnsWizard.CustCols.COLNAME"`
        `type="bool" />`

Then, under 

`        <tabpanel id="custcols" orient="vertical">`

just before the closing tag

`</tabpanel>`

Add a code snippet like this

`          <checkbox id="ColumnsWizard.COLNAME_checkbox" label="&ColumnsWizard.COLNAME.label;"`
            `preference="ColumnsWizard.CustCols.COLNAME"/>`


### prefs.js
Add a line like this one:

`pref("extensions.ColumnsWizard.CustCols.COLNAME", false);`


### mzcw-customcolumns.js
_work in progress..._

### mzcw-prefobserver.js
_work in progress..._

### mzcw-overlay.js
_work in progress..._

### overlay.properties
Append those lines at the end of the file

`ColumnsWizardCOLNAME.label=<Write here the column header display name>`

`ColumnsWizardCOLNAMEDesc.label=<Write here the column header tooltip>`

### settings.dtd
_work in progress..._



### Utility
Thunderbird source browser: [http://lxr.mozilla.org/comm-central/](http://lxr.mozilla.org/comm-central/)