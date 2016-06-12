## Change log for V-1.4

Please read carefully before upgrading sQcrm. For a fresh installation you may ignore all the steps.

In this release we have added few features which includes core changes along with bug fixes and custom report.

The major implementations are

### Custom Report :: Revenue Report
The purpose of this report is to generate the revenue details from the invoice payments. The report has 3 filter options viz `Current Month, Current FQ, Current Year`. While generating the report for a given filter it will also generate the previous `Month, FQ , Year` along with the current data for the comparison.

The changes done in 

- https://github.com/sQcrm/sqcrm/tree/master/plugins/InvoicePaymentPlugin/InvoicePaymentPlugin.class.php
Made small change in the file to centralized some functions in the core

- https://github.com/sQcrm/sqcrm/tree/master/modules/Report/CustomReports/RevenueByInvoicePayments
New custom report folder

- https://github.com/sQcrm/sqcrm/tree/master/plugins/InvoicePaymentPlugin/index.php
Used core invoice payment objects for the function access

### Introspect the Data History
There were some bugs observed in the data history recording and it fails or wrongfully adds the history. So the core of the feature was revisited and fixed a several issues.

The changes done in 

- https://github.com/sQcrm/sqcrm/tree/master/class/datahistory/DataHistory.class.php
Changes done in the function `add_history_value_changes()` to fix the issues

### Invoice Payment details on cpanel
Added the invoice payment details on the cPanel for customer access, this would will only show the payments which were made but there is no option as of now to make payments via the cPanel. This will be added in future release.

The changes done in 

- https://github.com/sQcrm/sqcrm/tree/master/cpanel/modules/Invoice/detail.php
Added the code to load the payment information for the invoice in cPanel

- https://github.com/sQcrm/sqcrm/tree/master/cpanel/view/detail_view_rightblock.php
Added the view for the invoice for payment details

- https://github.com/sQcrm/sqcrm/tree/master/cpanel/view/invoice_payment_view.php
View file for the invoice payments on cPanel

- https://github.com/sQcrm/sqcrm/tree/master/modules/Invoice/InvoicePayments.class.php
Added the invoice payment as a part of core of invoice module

- https://github.com/sQcrm/sqcrm/tree/master/includes/autoload.conf.inc.php
Included the object in the auto-loader

- https://github.com/sQcrm/sqcrm/tree/master/cpanel/includes/autoload.conf.inc.php
Included the object for cPanel

- https://github.com/sQcrm/sqcrm/tree/master/plugins/InvoicePaymentPlugin/index.php
Used core invoice payment objects for the function access


### Extend Plugin for detail list action button
We already have the plugin options for creating the detail view plugin and action plugin. However for the list view there was no option prior to this version. So extended the existing plugin core to allow the developers 
to create the plugin specifically action button on the list view page. This plugin will allow to access the selected items and module id and can perform some action. In addition this would allow to open a popup for creating any form.

The changes done in 

- https://github.com/sQcrm/sqcrm/tree/master/class/core/CRMPluginProcessor.class.php
Added function `process_listview_action_plugin()`

- https://github.com/sQcrm/sqcrm/tree/master/includes/modules.footer.inc.php
Added JS function to load the plugin resource via ajax `load_list_view_action_plugin()`

- https://github.com/sQcrm/sqcrm/tree/master/plugins.php
Added the code for enabling popup model loading via the plugin

- https://github.com/sQcrm/sqcrm/tree/master/view/listview.php
Added the code for calling the `CRMPluhttps://github.com/sQcrm/sqcrm/tree/master/ginProcessor::process_listview_action_plugin()`
Added the css class name `listdata_action` for the `datadisplay-outer` for button sections

- https://github.com/sQcrm/sqcrm/tree/master/plugins/ListviewAction/
A demo plugin for the list view action plugin

Checkout the documentation page for the step by step process to create plugin
http://www.sqcrm.com/documentation/plugins.html