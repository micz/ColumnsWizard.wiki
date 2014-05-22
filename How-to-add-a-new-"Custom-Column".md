**THIS PAGE IS VALID UP TO ADDON VERSION 3.1**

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

    <prefpane id="ColumnsWizard_PrefPane">
      <preferences>

Add a code snippet like this

    <preference id="ColumnsWizard.CustCols.AddCOLNAME"
        name="extensions.ColumnsWizard.CustCols.AddCOLNAME"
        type="bool" />

Then, under 

    <tabpanel id="custcols" orient="vertical">

just before the closing tag

    </tabpanel>

Add a code snippet like this

    <checkbox id="ColumnsWizard.AddCOLNAME_checkbox" label="&ColumnsWizard.AddCOLNAME.label;"
        preference="ColumnsWizard.CustCols.AddCOLNAME"/>


### prefs.js
Add a line like this one:

    pref("extensions.ColumnsWizard.CustCols.AddCOLNAME", false);


### mzcw-customcolumns.js
Add to the `miczColumnsWizard.CustCols` object the following methods.

    CreateDbObserver_COLNAME: {
    // Components.interfaces.nsIObserver
        observe: function(aMsgFolder, aTopic, aData)
            {
                miczColumnsWizard.CustCols.addCustomColumnHandler_COLNAME();
            }
    },

    columnHandler_COLNAME: {
        getCellText:      function(row, col) {
            return <This method must return the field value>;
        },
        getSortStringForRow: function(hdr) {return <This method must return the field value used for sorting>;},
        isString:            function() {return true;},
        getCellProperties:   function(row, col, props){},
        getRowProperties:    function(row, props){},
        getImageSrc:         function(row, col) {return null;},
        getSortLongForRow:   function(hdr) {return 0;}
    },
  
    addCustomColumnHandler_COLNAME: function() {
        gDBView.addColumnHandler("COLNAMECol_cw", this.columnHandler_COLNAME);
    },

Then add a new `case` in the `switch(coltype)` in the `addCustomColumn` method.

    case "COLNAME":
        if(document.getElementById("COLNAMECol_cw"))break;
        let labelString = _bundleCW.GetStringFromName("ColumnsWizardCOLNAME.label");
        let tooltipString = _bundleCW.GetStringFromName("ColumnsWizardCOLNAMEDesc.label");
        let COLNAMECol_cw = document.createElement("treecol");
        COLNAMECol_cw.setAttribute("id","ccCol_cw");
        COLNAMECol_cw.setAttribute("persist","hidden ordinal width");
        COLNAMECol_cw.setAttribute("hidden","true");
        COLNAMECol_cw.setAttribute("flex","4");
        COLNAMECol_cw.setAttribute("label",labelString);
        COLNAMECol_cw.setAttribute("tooltiptext",tooltipString);
        let COLNAMESplitter_cw = document.createElement("splitter");
        COLNAMESplitter_cw.setAttribute("class","tree-splitter");
        let element = document.getElementById("threadCols");
        element.appendChild(COLNAMESplitter_cw);
        element.appendChild(COLNAMECol_cw);
    break;

The `COLNAMECol_cw` attributes may be different depending on the new column's type.

Finally add a new `case` in the `switch(coltype)` in the `removeCustomColumn` method.

    case "COLNAME":
        let element = document.getElementById("COLNAMECol_cw");
        if(element) element.parentNode.removeChild(element);
    break;


### mzcw-prefobserver.js
Add a new `case` in the `switch(name)` in the `miczColumnsWizard.CWListener` object constructor.

    case "AddCOLNAME":
        var ObserverService = Components.classes["@mozilla.org/observer-service;1"].getService(Components.interfaces.nsIObserverService);
        if(branch.getBoolPref(name)){
            //checbox checked
            miczColumnsWizard.CustCols.addCustomColumn("COLNAME");
            ObserverService.addObserver(miczColumnsWizard.CustCols.CreateDbObserver_COLNAME, "MsgCreateDBView", false);
        }else{
            //checbox not checked
            miczColumnsWizard.CustCols.removeCustomColumn("COLNAME");
            ObserverService.removeObserver(miczColumnsWizard.CustCols.CreateDbObserver_COLNAME, "MsgCreateDBView");
        }
    break;



### mzcw-overlay.js
Add a new property to the `miczColumnsWizard` object.

    AddCOLNAME: false,

Then add this code snippet to the `miczColumnsWizard` `init` method.

    if(this.AddCOLNAME){
        //Add COLNAME custom column
        miczColumnsWizard.CustCols.addCustomColumn("COLNAME");
        var ObserverService = Components.classes["@mozilla.org/observer-service;1"].getService(Components.interfaces.nsIObserverService);
        ObserverService.addObserver(miczColumnsWizard.CustCols.CreateDbObserver_COLNAME, "MsgCreateDBView", false);
    }



### overlay.properties
Append those lines at the end of the file

    ColumnsWizardAddCOLNAME.label=<Write here the column header display name>
    ColumnsWizardAddCOLNAMEDesc.label=<Write here the column header tooltip>

### settings.dtd
Append this line at the end of the file

    <!ENTITY ColumnsWizard.AddCOLNAME.label "<Column name>">


### Utility
Thunderbird source browser: [http://lxr.mozilla.org/comm-central/](http://lxr.mozilla.org/comm-central/)