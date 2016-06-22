Please read carefully before upgrading sQcrm. For a fresh installation you may ignore all the steps.

In this current release we have mostly done UI related changes and mostly upgrading the plugins for 
data display.

The major implementations are

### Upgrade Datatable

We have upgraded the jQuery Datatable which is used for listview and report view.
The upgraded folder is below and recomended to use the new one.
- https://github.com/sQcrm/sqcrm/tree/master/js/plugins/DataTables

### DataTable plugin versions in config

- https://github.com/sQcrm/sqcrm/tree/master/includes/sqcrm.conf.inc.php
Added the following in 

```
// datatable plugin versions
define('DATATABLE_AUTOFILL_VERSION','2.1.2');
define('DATATABLE_BUTTONS_VERSION','1.2.1');
define('DATATABLE_COLREORDER_VERSION','1.3.2');
define('DATATABLE_VERSION','1.10.12');
define('DATATABLE_FIXEDCOLUMNS_VERSION','3.2.2');
define('DATATABLE_FIXEDHEADER_VERSION','3.1.2');
define('DATATABLE_KEYTABLE_VERSION','2.1.2');
define('DATATABLE_RESPONSIVE_VERSION','2.1.0');
define('DATATABLE_ROWRENDER_VERSION','1.1.2');
define('DATATABLE_SCOLLER_VERSION','1.4.2');
define('DATATABLE_SELECT_VERSION','1.2.0');
```

### Make list view responsive

This was done to fit the list view on smaller screen, since the list view can have a lot of headers (custom views)
so its difficult to fit to the screen depending on the size.
With this upgrade using DataTable responsive plugin the problem is solved. 
The changes/addition were done as

- https://github.com/sQcrm/sqcrm/tree/master/themes/custom-css/custom.css
We have done some indentation fixes on this file along with adding some new styles, but we recomend to use the new file with the changes
The newly added styles are

```
.right_large{
	width:70%;
	float:right;
	margin-right:0px;
	margin-bottom:3px;
	text-align:right;
}

.left_large{
	width:70%;
	float:left;
	margin-left:0px;
	margin-bottom:3px;
}
```
Changed `input-xlarge-100` as
```
.input-xlarge-100{
	width: 100%;
	height:100px;
}
```
Changes done on the following css class
`div.dataTables_length : width :100%;`
`div.dataTables_filter label: width :100%;`


- https://github.com/sQcrm/sqcrm/tree/master/popups/listdata_popup_modal.php
changes related to responsive table

- https://github.com/sQcrm/sqcrm/tree/master/view/listview_entry.php
changes related to responsive table

- https://github.com/sQcrm/sqcrm/tree/master/view/related_listview_each_entry.php
changes related to responsive table

- https://github.com/sQcrm/sqcrm/tree/master/view/related_listview_entry.php
changes related to responsive table

- https://github.com/sQcrm/sqcrm/tree/master/view/detail_view_entry.php
changes for the detail view 

- includes/jquery.header.inc.php
Added the new libs

```
<script type="text/javascript" src="/js/plugins/DataTables/datatables.min.js"></script>
<script type="text/javascript" src="/js/plugins/DataTables/Responsive-<?php echo DATATABLE_RESPONSIVE_VERSION;?>/js/dataTables.responsive.min.js"></script>
```

The above changes also covers `Make list view search state save` 

### Add/Edit form on small screen is not responsive

- https://github.com/sQcrm/sqcrm/tree/master/modules/User/add.php

- https://github.com/sQcrm/sqcrm/tree/master/modules/User/edit.php

- https://github.com/sQcrm/sqcrm/tree/master/view/add_view_form_fields.php

- https://github.com/sQcrm/sqcrm/tree/master/view/edit_view_form_fields.php

- https://github.com/sQcrm/sqcrm/tree/master/themes/custom-css/custom.css 


### Report / Custom Report export options to html5

The changes were done on the following files to replace the old code and add the new code for HTML5 export buttons of
DataTable

- https://github.com/sQcrm/sqcrm/tree/master/modules/Report/CustomReports/ActivityByTypes/view/report_view.php

- https://github.com/sQcrm/sqcrm/tree/master/modules/Report/CustomReports/ActivityPendingVsCompleted/view/report_view.php

- https://github.com/sQcrm/sqcrm/tree/master/modules/Report/CustomReports/ProspectForecast-30-60-90/view/report_view.php

- https://github.com/sQcrm/sqcrm/tree/master/modules/Report/CustomReports/ProspectFunnel/view/report_view.php

- https://github.com/sQcrm/sqcrm/tree/master/modules/Report/CustomReports/ProspectLostByLostReason/view/report_view.php

- https://github.com/sQcrm/sqcrm/tree/master/modules/Report/CustomReports/ProspectLostToCompetitor/view/report_view.php

- https://github.com/sQcrm/sqcrm/tree/master/modules/Report/CustomReports/ProspectWinByUsers/view/report_view.php

- https://github.com/sQcrm/sqcrm/tree/master/modules/Report/CustomReports/RevenueByInvoicePayments/view/report_view.php

- https://github.com/sQcrm/sqcrm/tree/master/modules/Report/run_report.php
