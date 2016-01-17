## Change log for V-0.8

Please read carefully before upgrading sQcrm. For a fresh installation you may ignore all the steps but need to make sure add the cronjob or create the mysql event scheduler [here](https://github.com/abhikchakraborty/sqcrm/wiki/Change-log-v-0.8#cronjob-to-delete-the-older-queue)

In this release the 2 major implementations were 

1. Widgets for homepage (dashboard)

2. Queue module

### Widgets for homepage (dashboard)
The idea of having this feature is to allow ability to add more widgets on home page without having to change anything on the core of the CRM. Hence the implementation was done such that as a developer I can add more widgets and they will be available for homepage. 
In future we will have some enhancement for the homepage where we can create multiple dashboards.

### Queue module
This is more like a utility module. The purpose of this module is to add some entity to queue so that at later point we can visit the queue and see what all needs to be worked on.
Right now the queue data will be listed based on `iduser` irrespective of the hierarchy and global permissions.
In the future release we will add more changes on the permission setting and add a new sharing permission `Only me` so that setting that permission for `Sharing Rules` will enable data to be available only for the user and thus not allowing top level users to access these. Since for the Queue module it makes more sense to have these kind of sharing rules.

With the current release a lot of changes were done along with removal/deprecate of some existing code. 

### DB changes for Homepage widget
The following table is created for the same
```sql
create table user_dashboard_widgets (
 iduser_dashboard_widgets int NOT NULL auto_increment,
 widget_name varchar(200),
 iduser int,
 sort_order int,
 position int,
 PRIMARY KEY (`iduser_dashboard_widgets`),
 key `widget_name_idx`(`widget_name`),
 key `iduser_idx`(`iduser`),
 key `sort_order_idx`(`sort_order`)
)engine=innodb DEFAULT CHARSET=utf8;
```

### New files which were added for this feature
- Added the core for the widget object https://github.com/abhikchakraborty/sqcrm/blob/master/class/core/CRMDashboardWidget.class.php
- Added object for Home module widget processor https://github.com/abhikchakraborty/sqcrm/blob/master/modules/Home/DashboardWidgetProcessor.class.php
- Added the widget handler https://github.com/abhikchakraborty/sqcrm/blob/master/widgets.php
- Added few widgets which were earlier part of home page components https://github.com/abhikchakraborty/sqcrm/tree/master/widgets
- Changed https://github.com/abhikchakraborty/sqcrm/blob/master/modules/Home/index.php to use load the widgets on home page
- Added a new style `li_no_number` on https://github.com/abhikchakraborty/sqcrm/blob/master/themes/custom-css/custom.css#L493
- Changed home page view for loading the widgets https://github.com/abhikchakraborty/sqcrm/blob/master/view/homepage_view.php
- Changed https://github.com/abhikchakraborty/sqcrm/blob/master/view/detail_view_toptabs.php and removed home page component options

### Removed files
- view/homepage_without_component_view.php
- view/homepage_calls_and_events.php
- view/homepage_leads_by_status_view.php
- view/homepage_livefeed_view.php
- view/homepage_prospect_by_salesstage_view.php
- view/homepage_prospect_pipeline_salesstage_view.php

### DB changes for Queue module
Note that currently we have to activate the module manually hence it requires some DB changes to be done. 
- queue table
```sql
create table queue
(
 idqueue int NOT NULL auto_increment,
 sqcrm_record_id int,
 iduser int,
 related_module_id int,
 queue_date date,
 PRIMARY KEY (`idqueue`),
 KEY `iduser_idx` (`iduser`),
 KEY `related_module_id_idx`(`related_module_id`),
 KEY `queue_date_idx`(`queue_date`)
)engine=innodb DEFAULT CHARSET=utf8;

create table queue_module_rel 
(
 idqueue_module_rel int not null auto_increment,
 idmodule int,
 primary key (idqueue_module_rel)
)engine=innodb DEFAULT CHARSET=utf8;

insert into queue_module_rel (idmodule) values (3),(4),(5),(6),(11),(12),(13),(14),(15),(16) ;

```
Note that queue is not allowed for Calendar as per insert on `queue_module_rel` since the calendar entry are already being shown as widget on the dashboard.

- Add module
```sql
insert into module (`name`,`active`,`module_label`,`module_sequence`,`menu_item`) values ('Queue',1,'Queue',18,1);
```
- Add data share relation
```sql
insert into module_datashare_rel(idmodule,permission_flag) values (18,4);
```
- Module standard permission
```sql
insert into module_standard_permission (idmodule,idstandard_permission) values (18,1),(18,2),(18,3);
```
- Profile module relation
Note that if new profiles are created in the existing CRM or some profiles are deleted then the below query may change. All you need to get all the `idprofile` from `profile` table and create the insert query as below. If no profile is added or deleted then just the following insert query will do it
```sql
insert into `profile_module_rel` (`idprofile`,`idmodule`,`permission_flag`) values (1,18,1);
insert into `profile_module_rel` (`idprofile`,`idmodule`,`permission_flag`) values (2,18,1);
insert into `profile_module_rel` (`idprofile`,`idmodule`,`permission_flag`) values (3,18,1);
```

- Profile standard permission relation
We need to do the same as above i.e. listing out the `idprofile` and create the insert query for each if profile is deleted or created else just the following will do
```sql
insert into profile_standard_permission_rel (idprofile,idmodule,idstandard_permission,permission_flag)
values (1,18,1,1),(1,18,2,1),(1,18,3,1);

insert into profile_standard_permission_rel (idprofile,idmodule,idstandard_permission,permission_flag)
values (2,18,1,1),(2,18,2,1),(2,18,3,1);

insert into profile_standard_permission_rel (idprofile,idmodule,idstandard_permission,permission_flag)
values (3,18,1,1),(3,18,2,1),(3,18,3,1);
```

### File changes for Queue module
- Changed to close the calendar after selecting a date https://github.com/abhikchakraborty/sqcrm/blob/master/class/fields/fieldtypes/FieldType9.class.php
- Added messages related to queue module https://github.com/abhikchakraborty/sqcrm/blob/master/js/i18n_message.js
- Adjusted to load only the detail section without right block and note for queue entity pop-up https://github.com/abhikchakraborty/sqcrm/blob/master/view/detail_view_entry.php
- Added queue add/edit/delete section for entity detail view https://github.com/abhikchakraborty/sqcrm/blob/master/view/detail_view_rightblock_actions.php

### Created the new files for Queue module
- https://github.com/abhikchakraborty/sqcrm/tree/master/modules/Queue
- https://github.com/abhikchakraborty/sqcrm/blob/master/view/queue_entry_related.php
- https://github.com/abhikchakraborty/sqcrm/blob/master/view/queue_entry_view.php
- https://github.com/abhikchakraborty/sqcrm/blob/master/view/queue_view.php

### Finally for both the modules the core objects were added to auto loader
- https://github.com/abhikchakraborty/sqcrm/blob/master/includes/autoload.conf.inc.php

### Cronjob to delete the older queue
- https://github.com/abhikchakraborty/sqcrm/blob/master/crons/cron_delete_oldqueue.php, add this to crontab to run everyday once.

This could also be done using [mysql event scheduler](https://dev.mysql.com/doc/refman/5.7/en/event-scheduler.html)
The scheduler could be created as 
```sql
delimiter //
create event if not exists clean_old_queue
on schedule every 24 hour
do
begin
 delete from `queue`
 where 
`queue_date` <= date_sub(curdate(),interval 2 day)
end; //
delimiter ;
```