## Change log for V-1.1

Please read carefully before upgrading sQcrm. For a fresh installation you may ignore all the steps.

In this release we have the following major changes and implementations are 

1. Prospect Close Lost reason
2. Built in reports (Custom Reports)

### Prospect Close Lost reason
An essential piece was missing within the sQcrm, i.e. when a prospect is lost there was no way record the lost reason. In this current version we have added that missing piece. 

- This requires some DB changes to be done for the migration and they are as 
```sql
insert into block (idmodule,block_label,sequence)
values
(5,'Close Lost Information',2) ;

update block set sequence = 3 where idblock = 15 ;

insert into fields
(field_name,field_label,field_sequence,idblock,table_name,field_type,is_editable,display,idmodule)
values
('lost_reason','Lost Reason','11',37,'potentials',5,0,1,5);

insert into fields
(field_name,field_label,field_sequence,idblock,table_name,field_type,is_editable,display,idmodule)
values
('competitor_name','Competitor Name','12',37,'potentials',5,0,1,5);

alter table potentials add column lost_reason varchar(200) ;

alter table potentials add column competitor_name varchar(200) ;
```

- Make sure before running the above sql make sure to take a backup of your DB first. If you have created some custom blocks then you may have different `idblock` if you have not created any then it should have `37` and should work

- Once you are done adding the new fields make sure to add the Combo values from Setting page.

There were some changes on the files were done and they are

- custom_validator() function modification
https://github.com/sQcrm/sqcrm/blob/master/js/common.js#L182

- create_new_potential_converted() function modification
https://github.com/sQcrm/sqcrm/blob/master/modules/Leads/LeadConversion.class.php#L337

- added options for `Close Lost` on popup view lead conversion
https://github.com/sQcrm/sqcrm/blob/master/popups/convert_lead_modal.php


### Built in reports (Custom Reports)
In this release we have introduced Inbuilt Reports and the idea is to create an architecture for inbuilt reports so that the developers can create more reports as needed.
Along with this release we are providing 3 in-built reports and will have more in the coming days.

For this we have to do some changes in the core other than creating inbuilt reports.

The changes are

- moved some functions from `ReportFilter` class to Utils
https://github.com/sQcrm/sqcrm/blob/master/class/utils/CommonUtils.class.php

- adjusted the menu
https://github.com/sQcrm/sqcrm/blob/master/includes/pagetop.inc.php

- JS messages
https://github.com/sQcrm/sqcrm/blob/master/js/i18n_message.js

- copied some function def to CommonUtils
https://github.com/sQcrm/sqcrm/blob/master/modules/Report/ReportFilter.class.php

- added JS error message string instead of English text
https://github.com/sQcrm/sqcrm/blob/master/modules/Report/run_report.php

- a new class for custom reports handler
https://github.com/sQcrm/sqcrm/blob/master/modules/Report/CustomReport.class.php

- the file for custom report handler
https://github.com/sQcrm/sqcrm/blob/master/modules/Report/custom_report.php

- view page for custom reports
https://github.com/sQcrm/sqcrm/blob/master/view/customreport_view.php

- new folder to have all the custom reports
https://github.com/sQcrm/sqcrm/blob/master/modules/Report/CustomReports/

- `get_user_where_condition()` did some change on core of getting user where condition for the modules
https://github.com/sQcrm/sqcrm/blob/master/class/core/CRMActionPermission.class.php

- added `modules/Report/CustomReport.class.php`
https://github.com/sQcrm/sqcrm/blob/master/includes/autoload.conf.inc.php

- `get_groups_by_user()`, made some improvement on this core function
https://github.com/sQcrm/sqcrm/blob/master/modules/Settings/GroupUserRelation.class.php

- `set_user_crm_privileges()`, made some improvement on this core function

- `get_subordinate_users_by_iduser()`, made some improvement on this core function
https://github.com/sQcrm/sqcrm/blob/master/modules/User/User.class.php


