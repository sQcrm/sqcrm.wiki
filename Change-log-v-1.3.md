## Change log for V-1.3

Please read carefully before upgrading sQcrm. For a fresh installation you may ignore all the steps.

In this release we have implemented few custom reports which are very important for the CRM along with some core changes and plugin to support the invoice payments.

The major implementations are

### Prospect lost to competitor custom report

This is one import report for the business owner to know how many prospect is lost to the competitor by amount 
and by value. This would give some direction to the business to know the reason for loosing the prospect and 
then take appropriate action.

### Activity Pending Vs Completed by type by user custom report

This is another report which is important to know how sales people are doing for marking calls and meeting and give a fair idea on how many calls/meetings are completed vs pending

### Prospect lost by lost reason custom report

This similar to the report `Prospect lost to competitor` however in this case it would get all the different 
lost reason for the prospect. This could help the business to act on the reason of lost and make better conversion.

### Prospect win by users custom report

This is to show the prospect win by individual users in CRM, this would also consider the groups meaning if a 
prospect is associated to a group and if the prospect is won then the credit goes to the associated users by 
default. The data will show the associated members of the group. Each business may have their own logic for 
credit share but this report will highlight these details.

### Calendar bulk status change

This feature is added to allow bulk update of calendar activity and change the status

### Invoice Payment add option

This initially was thought to be within the core, however it was never implemented. In this release we have done the core work which includes the DB addition and then a plugin to allow add of invoice payments.
Currently the payment details need to be added manually, but we will extend this in future where customer can pay using online payment page.

The file changes are

-Invoice Payment plugin
https://github.com/sQcrm/sqcrm/tree/master/plugins/InvoicePaymentPlugin

- Paymentlog Object
https://github.com/sQcrm/sqcrm/blob/master/class/core/Paymentlog.class.php

- Prospect lost to competitor 
https://github.com/sQcrm/sqcrm/tree/master/modules/Report/CustomReport/ProspectLostToCompetitor

- Small fix on Activity by activity type
https://github.com/sQcrm/sqcrm/tree/master/modules/Report/CustomReports/ActivityByTypes/ActivityByTypes.class.php

- Activity pending vs completed report
https://github.com/sQcrm/sqcrm/tree/master/modules/Report/CustomReports/ActivityPendingVsCompleted/

- Prospect lost by lost reason report
https://github.com/sQcrm/sqcrm/tree/master/modules/Report/CustomReports/ProspectLostByLostReason/

