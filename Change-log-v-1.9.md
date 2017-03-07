## Change log for V-1.9

Please read carefully before upgrading sQcrm. For a fresh installation you may ignore all the steps.

This release was mostly on implementing the Project module and some bug fixes. 

We do not have a automated way as of now to integrate a new module and requires some manual work to do so.
For this module we have a custom permission option for the Project and we do not need the standard permission 
and datashare setup for this module.

The most of the operations are DB related so we will first add the steps to activate the Project module.

### Activate project module

Here are the set of the DB queries need to be executed to enable the Project Module

```sql
// add module
insert into module (`name`,`active`,`module_label`,`module_sequence`,`menu_item`) values ('Project',1,'Project',19,1);

// profile module rel
insert into `profile_module_rel` (`idprofile`,`idmodule`,`permission_flag`) values (1,19,1);
insert into `profile_module_rel` (`idprofile`,`idmodule`,`permission_flag`) values (2,19,1);
insert into `profile_module_rel` (`idprofile`,`idmodule`,`permission_flag`) values (3,19,1);

// profile standard permission rel
insert into profile_standard_permission_rel (idprofile,idmodule,idstandard_permission,permission_flag)
values (1,19,1,1),(1,19,2,1),(1,19,3,1);

insert into profile_standard_permission_rel (idprofile,idmodule,idstandard_permission,permission_flag)
values (2,19,1,1),(2,19,2,1),(2,19,3,1);

insert into profile_standard_permission_rel (idprofile,idmodule,idstandard_permission,permission_flag)
values (3,19,1,1),(3,19,2,1),(3,19,3,1);

//blocks
insert into `block` (`idmodule`,`block_label`,`sequence`) values (19,'Project Information',1); //38
insert into `block` (`idmodule`,`block_label`,`sequence`) values (19,'Custom Information',1); //39

// The blocks id may change if you have added more blocks than the available blocks within the CRM and hence need to change 
// below field insert queries by adding the correct block id

insert into `fields`(`field_name`,`field_label`,`field_sequence`,`idblock`,`idmodule`,`table_name`,`field_type`,`field_validation`,`is_editable`,`display`)
values('project_name','Project Name',1,38,19,'project',1,'{"required":true}',0,1);

insert into `fields`(`field_name`,`field_label`,`field_sequence`,`idblock`,`idmodule`,`table_name`,`field_type`,`field_validation`,`is_editable`,`display`)
values('idorganization','Organization Name',2,38,19,'project',131,'',0,1);

insert into `fields`(`field_name`,`field_label`,`field_sequence`,`idblock`,`idmodule`,`table_name`,`field_type`,`field_validation`,`is_editable`,`display`)
values('project_status','Project Status',3,38,19,'project',5,'',0,1);

insert into `fields`(`field_name`,`field_label`,`field_sequence`,`idblock`,`idmodule`,`table_name`,`field_type`,`field_validation`,`is_editable`,`display`)
values('description','Project Description',4,38,19,'project',2,'',0,1);

insert into `fields`(`field_name`,`field_label`,`field_sequence`,`idblock`,`idmodule`,`table_name`,`field_type`,`field_validation`,`is_editable`,`display`)
values('start_date','Start Date',5,38,19,'project',9,'',0,1);

insert into `fields`(`field_name`,`field_label`,`field_sequence`,`idblock`,`idmodule`,`table_name`,`field_type`,`field_validation`,`is_editable`,`display`)
values('due_date','Due Date',6,38,19,'project',9,'',0,1);

insert into `fields`(`field_name`,`field_label`,`field_sequence`,`idblock`,`idmodule`,`table_name`,`field_type`,`field_validation`,`is_editable`,`display`)
values('assigned_to','Assigned To',7,38,19,'project',15,'',0,1);

insert into `fields`(`field_name`,`field_label`,`field_sequence`,`idblock`,`idmodule`,`table_name`,`field_type`,`field_validation`,`is_editable`,`display`)
values('budgeted_hours','Budgeted Hours',8,38,19,'project',1,'',0,1);

insert into `fields`(`field_name`,`field_label`,`field_sequence`,`idblock`,`idmodule`,`table_name`,`field_type`,`field_validation`,`is_editable`,`display`)
values('budgeted_amount','Budgeted Amount',9,38,19,'project',30,'',0,1);

insert into fields (field_name,field_label,field_sequence,idblock,idmodule,table_name,field_type,display)
values
('added_on','Project Date Added',0,0,19,'project',9,0);

insert into fields (field_name,field_label,field_sequence,idblock,idmodule,table_name,field_type,display)
values
('last_modified','Project Last Modified Date',0,0,19,'project',9,0);

insert into fields (field_name,field_label,field_sequence,idblock,idmodule,table_name,field_type,display)
values
('last_modified','Project Last Modified Date',0,0,19,'project',9,0);

insert into fields (field_name,field_label,field_sequence,idblock,idmodule,table_name,field_type,display)
values
('idproject','Project Id',0,0,19,'project',1,0);

insert into `custom_view_module_rel`(`idmodule`) values (19);

create table `project`(
 idproject int NOT NULL auto_increment,
 project_name varchar(200),
 idorganization int,
 project_status varchar(100),
 description text,
 iduser int,
 deleted tinyint(1) default 0,
 start_date date,
 due_date date,
 budgeted_hours decimal(7,2),
 budgeted_amount decimal(10,3),
 added_on datetime,
 last_modified datetime,
 last_modified_by int,
 PRIMARY KEY (`idproject`),
 KEY `project_name_idx`(`project_name`),
 KEY `project_status_idx`(`project_status`),
 KEY `iduser_idx`(`iduser`),
 KEY `deleted_idx`(`deleted`)
)ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;

create table `project_to_grp_rel`(
  `idproject_to_grp_rel` int NOT NULL auto_increment,
  `idproject` int NOT NULL,
  `idgroup` int,
   PRIMARY KEY (`idproject_to_grp_rel`),
   KEY `idproject_idx`(`idproject`),
   KEY `idgroup_idx`(`idgroup`)
)ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;

create table `project_custom_fld`(
  `idproject_custom_fld` int NOT NULL auto_increment,
  `idproject` int NOT NULL,
   PRIMARY KEY (`idproject_custom_fld`),
   KEY `idproducts_idx` (`idproject`)
)ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8 ;

create table `project_members`(
  `idproject_members` int NOT NULL auto_increment,
  `idproject` int,
  `iduser` int,
  `sender` int,
  `accepted` tinyint(1) default 0,
  PRIMARY KEY (`idproject_members`),
  KEY `idproject_idx`(`idproject`),
  KEY `iduser_idx`(`iduser`),
  KEY `accepted_idx`(`accepted`)
)ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;


create table `project_permission`(
 idproject_permission int NOT NULL auto_increment,
 idproject int,
 task_create tinyint(1),
 task_edit tinyint(1),
 task_close tinyint(1),
 task_assignees tinyint(1),
 project_members tinyint(1),
 permission_changer TEXT,
 PRIMARY KEY (`idproject_permission`),
 KEY `idproject_idx`(`idproject`)
)ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;

// Combo values for project_status, the idfields may change and need to check in the DB before adding the following

insert into `combo_values` (`idfields`,`combo_option`,`combo_value`,`sequence`) values (326,'Pick One','Pick One',1);
insert into `combo_values` (`idfields`,`combo_option`,`combo_value`,`sequence`) values (326,'Active','Active',2);
insert into `combo_values` (`idfields`,`combo_option`,`combo_value`,`sequence`) values (326,'On Hold','On Hold',3);
insert into `combo_values` (`idfields`,`combo_option`,`combo_value`,`sequence`) values (326,'Completed','Completed',4);
insert into `combo_values` (`idfields`,`combo_option`,`combo_value`,`sequence`) values (326,'Closed','Closed',5);

```


The other DB changes/addition are as below

```sql
create table tasks (
 idtasks int NOT NULL auto_increment,
 task_title varchar(200),
 idproject int,
 created_by int,
 date_created datetime,
 priority int,
 task_status int,
 due_date date,
 PRIMARY KEY (`idtasks`),
 key `idproject_idx`(`idproject`),
 key `created_by_idx`(`created_by`),
 key `priority_idx`(`priority`),
 key `task_status_idx`(`task_status`)
)ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;


create table task_status (
 idtask_status int NOT NULL auto_increment,
 status varchar(200),
 PRIMARY KEY (`idtask_status`)
)ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;

insert into task_status (status) 
values
('Open'),('Closed'),('Reopen');

create table task_priority (
 idtask_priority int NOT NULL auto_increment,
 priority varchar(200),
 PRIMARY KEY (`idtask_priority`)
)ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;

insert into task_priority (priority) 
values
('None'),('Low'),('Medium'),('High'),('Critical');

create table task_assignee (
 idtask_assignee int NOT NULL auto_increment,
 idtasks int,
 iduser int,
 PRIMARY KEY (`idtask_assignee`),
 key `idtasks_idx`(`idtasks`),
 key `iduser_idx`(`iduser`)
)ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;

create table task_labels (
 idtask_labels int NOT NULL auto_increment,
 label varchar(200),
 PRIMARY KEY (`idtask_labels`),
 key `label_idx`(`label`)
)ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;

insert into task_labels (label) 
values
('bug'),('feature'),('enhancement'),('help wanted'),('question'),('invalid'),('documentation'),('research'),
('specification');

create table task_label_rel (
 idtask_label_rel int NOT NULL auto_increment,
 idtasks int,
 idtask_labels int,
 PRIMARY KEY (`idtask_label_rel`),
 key `idtasks_idx`(`idtasks`),
 key `idtask_labels_idx`(idtask_labels)
)ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;

create table task_activity (
 idtask_activity int NOT NULL auto_increment,
 idtasks int,
 iduser int,
 description TEXT,
 date_added datetime,
 activity_type tinyint(2),
 allow_note_edit tinyint(1) default 0,
 time_log decimal(5,2),
 PRIMARY KEY (`idtask_activity`),
 key `idtasks_idx`(`idtasks`),
 key `iduser_idx`(`iduser`),
 key `activity_type_idx`(`activity_type`)
)ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;

create table project_email_subscription (
 idproject_email_subscription int NOT NULL auto_increment,
 idproject int,
 iduser int,
 subscription_flag tinyint(1),
 PRIMARY KEY (`idproject_email_subscription`),
 key idproject_idx(idproject),
 key iduser_idx(iduser)
)ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;


```

There are lot of email implementation for this module and hence the email templates

```sql
insert into emailtemplate (`subject`,`bodyhtml`,`name`,`sendername`,`senderemail`,`language`,`iduser`)
values
(
'{sQcrm} [sender_firstname] [sender_lastname] has invited you to join [project_name]',
'[firstname],<br />
[sender_firstname] [sender_lastname] has invited you to join <b>[project_name]</b>. <br />
Please <a href="[activation_url]">click here</a> to accept the invitation.<br />
If the above link does not work please copy and paste the following url on browser.<br />
[activation_url]<br /><br />
[CRM_NAME]
',
'project_invitation',
'sQcrm.com',
'donot_reply@sQcrm.com',
'en_US',
1
);


insert into emailtemplate (`subject`,`bodyhtml`,`name`,`sendername`,`senderemail`,`language`,`iduser`)
values
(
'{sQcrm} [firstname] [lastname] has accepted the invitation to join [project_name]',
'[sender_firstname],<br />
[firstname] [lastname] has accepted your invitation to join <b>[project_name]</b>. <br /><br />
[CRM_NAME]
',
'project_invitation_accepted',
'sQcrm.com',
'donot_reply@sQcrm.com',
'en_US',
1
);

insert into emailtemplate (`subject`,`bodyhtml`,`name`,`sendername`,`senderemail`,`language`,`iduser`)
values
(
'{sQcrm} [firstname] [lastname] has rejected the invitation to join [project_name]',
'[sender_firstname],<br />
[firstname] [lastname] has rejected your invitation to join <b>[project_name]</b>. <br /><br />
[CRM_NAME]
',
'project_invitation_rejected',
'sQcrm.com',
'donot_reply@sQcrm.com',
'en_US',
1
);

insert into emailtemplate (`subject`,`bodyhtml`,`name`,`sendername`,`senderemail`,`language`,`iduser`)
values
(
'{sQcrm} [firstname] [lastname] your access has been revoked from [project_name]',
'[firstname] [lastname] your access to the project <b>[project_name] has been revoked.</b>. <br />
You can still access other projects where you are a member of or projects created by you.<br /><br />
[CRM_NAME]
',
'project_revoke_access',
'sQcrm.com',
'donot_reply@sQcrm.com',
'en_US',
1
);

insert into emailtemplate (`subject`,`bodyhtml`,`name`,`sendername`,`senderemail`,`language`,`iduser`)
values
(
'{sQcrm} [assignee_firstname] has assigned you {[task_title]}',
'[firstname],<br />
[assignee_firstname] has assigned you to the task <a href="[task_url]">[task_title]</a> on project [project_name]<br />
If the above link does not work please copy and paste the following url on browser.<br />
[task_url]
<br /><br />
[CRM_NAME]
',
'project_task_assigned',
'sQcrm.com',
'donot_reply@sQcrm.com',
'en_US',
1
);

insert into emailtemplate (`subject`,`bodyhtml`,`name`,`sendername`,`senderemail`,`language`,`iduser`)
values
(
'{[CRM_NAME]} {[project_name]}: [task_title]',
'[task_note]
<br /><br />
<a href="[task_note_url]">click here </a> to view the discussion.
<br />
If the above link does not work please copy and paste the following url on browser.<br />
[task_note_url]
<br /><br />
[CRM_NAME]
',
'project_task_note',
'sQcrm.com',
'donot_reply@sQcrm.com',
'en_US',
1
);


insert into emailtemplate (`subject`,`bodyhtml`,`name`,`sendername`,`senderemail`,`language`,`iduser`)
values
(
'{[CRM_NAME]} {[project_name]}: [firstname] has mentioned you on {[task_title]}',
'[task_note]
<br /><br />
<a href="[task_note_url]">click here </a> to view the discussion.
<br />
If the above link does not work please copy and paste the following url on browser.<br />
[task_note_url]
<br /><br />
[CRM_NAME]
',
'project_task_note_mention',
'sQcrm.com',
'donot_reply@sQcrm.com',
'en_US',
1
);


insert into emailtemplate (`subject`,`bodyhtml`,`name`,`sendername`,`senderemail`,`language`,`iduser`)
values
(
'{[CRM_NAME]} {[project_name]}: {[task_title]}',
'[task_note]
<br /><br />
<a href="[task_url]">click here </a> to view the task.
<br />
If the above link does not work please copy and paste the following url on browser.<br />
[task_url]
<br /><br />
[CRM_NAME]
',
'project_new_task',
'sQcrm.com',
'donot_reply@sQcrm.com',
'en_US',
1
);


```

There has been some core changes being done for this which was needed for allowing custom permission on a module.
The main changes done as below

https://github.com/sQcrm/sqcrm/tree/master/class/core/CRMActionPermission.class.php
- made changes to permission section on `action_permitted()` to check custom permission and load that for the module
- Added a new function `has_custom_permissions()` 

https://github.com/sQcrm/sqcrm/tree/master/class/datadisplay/DataDisplay.class.php
- removed some un-necessary commented codes


https://github.com/sQcrm/sqcrm/tree/master/listdata.php
- Changes for the listdata for the Project module.

Data history save broken and it happens when the module is selected from the drop down, the submit button does not 
work due to ajax loaded content.

Fixed that and the changes done in

https://github.com/sQcrm/sqcrm/tree/master/class/DataHistory/DataHistoryFieldOption.class
- The function is modidied to work in accordance with the fronend changes.

https://github.com/sQcrm/sqcrm/tree/master/view/datahistory_fields_view.php
https://github.com/sQcrm/sqcrm/tree/master/view/datahistory_fields_entry_view.php
- The view files for this fix.

https://github.com/sQcrm/sqcrm/tree/master/modules/Project/
- Project module

https://github.com/sQcrm/sqcrm/tree/master/modules/User/User.class.php
- changed event login function

https://github.com/sQcrm/sqcrm/tree/includes/autoload.conf.inc.php
- Loaded Project module objects

https://github.com/sQcrm/sqcrm/tree/master/.htaccess
- URL rewrites for Project module

https://github.com/sQcrm/sqcrm/tree/master/class/utils/CommonUtils.class.php
- Some utility functions

https://github.com/sQcrm/sqcrm/tree/master/js/i18n_message.js
- Messages for the Javascript

https://github.com/sQcrm/sqcrm/tree/master/themes/custom-css/custom.css
- Custom CSS for task timeline and Project module related features

https://github.com/sQcrm/sqcrm/tree/master/view/detail_view_rightblock_actions.php
- Added the section for project detail view

https://github.com/sQcrm/sqcrm/tree/master/view/detail_view_toptabs.php
- Added a project permission tab for project detail page

https://github.com/sQcrm/sqcrm/tree/master/modules/Email/SQEmailer.class.php
- Made some change to support manual setting of from email while sending the email.

https://github.com/sQcrm/sqcrm/tree/master/view/project_members_entry_view.php
- Project members entry

https://github.com/sQcrm/sqcrm/tree/master/view/project_members_view.php
- Project members view for the right block

https://github.com/sQcrm/sqcrm/tree/master/view/project_permission_view.php
- Project permission view for the tab

https://github.com/sQcrm/sqcrm/tree/master/view/project_email_subscription_entry_view.php
- Project email subscription

https://github.com/sQcrm/sqcrm/tree/master/view/project_email_subscription_view.php
- Project email subscription entry

https://github.com/sQcrm/sqcrm/tree/master/view/task_create_view.php
- Task create view

https://github.com/sQcrm/sqcrm/tree/master/view/task_detail_view.php
- Task detail view

https://github.com/sQcrm/sqcrm/tree/master/view/login_view.php
- added some code to pass the # from the url to be re-directed after login

https://github.com/sQcrm/sqcrm/tree/master/sqlibs/paginator/
- Pagination library for the PHP `"jasongrimes/paginator": "~1.0"`

https://github.com/sQcrm/sqcrm/tree/master/env.sample
- ENV varible sample file

https://github.com/sQcrm/sqcrm/tree/master/includes/sqcrm.conf.inc.php
- Some changes in the config to load the value from ENV variables

https://github.com/sQcrm/sqcrm/tree/master/js/plugins/magicsuggest/
- JQuery plugin for suggestion combo (multi select)

https://github.com/sQcrm/sqcrm/tree/master/js/plugins/simplemde/
- Markdown editor

https://github.com/sQcrm/sqcrm/tree/master/class/datahistory/DataHistory.class.php
https://github.com/sQcrm/sqcrm/tree/master/class/datahistory/DataHistoryDisplay.class.php

- Made some changes to the above class to support custom history other than the field changes


Here is the files list for this release https://github.com/sQcrm/sqcrm/pull/253/files
