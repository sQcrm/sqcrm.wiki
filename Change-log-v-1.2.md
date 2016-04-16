## Change log for V-1.2

Please read carefully before upgrading sQcrm. For a fresh installation you may ignore all the steps.

In this release the major implementation was **Customer Portal**. This needed few changes in the core as well as DB changes. The change log are as

First we will outline the DB changes that were done for this release followed by the file changes.

The DB changes are as

```sql
CREATE TABLE `cpanel_user` (
  `idcpanel_user` int NOT NULL AUTO_INCREMENT,
  `email` varchar(200) DEFAULT NULL,
  `password` varchar(200) DEFAULT NULL,
  `idcontacts` int DEFAULT 0,
  `idorganization` int,
  PRIMARY KEY (`idcpanel_user`),
  KEY `cpanel_email_idx` (`email`),
  KEY `cpanel_idcontacts_idx` (`idcontacts`),
  KEY `cpanel_idorganization_idx`(`idorganization`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 ;

insert into emailtemplate 
(subject,bodyhtml,name,sendername,senderemail,language,iduser)
values
(
'sQcrm customer portal login details',
'[firstname],<br />
Your login has been activated for sQcrm customer portal <br />
The login details are - <br />
Email : [email] <br />
Password : [password] <br />
Please <a href="[portal_url]">click here</a> to login in customer portal<br />
If the above link does not work please copy and paste the following url on browser.<br />
[portal_url]<br />
Please change your password after you login to customer portal
<br /><br />
[CRM_NAME]',
'send_portal_login_details',
'sQcrm.com',
'donot_reply@sQcrm.com',
'en_US',
1
);

create table cpanel_modules (
 `idcpanel_modules` int NOT NULL AUTO_INCREMENT,
 `idmodule` int,
 PRIMARY KEY (`idcpanel_modules`),
 KEY idmodule_idx(idmodule)
)ENGINE=InnoDB DEFAULT CHARSET=utf8 ;

insert into cpanel_modules 
(idmodule) values (13),(15) ;

create table cpanel_modules_org (
 `idcpanel_modules_org` int NOT NULL AUTO_INCREMENT,
 `idorganization` int,
 `idmodule` int,
 PRIMARY KEY (`idcpanel_modules_org`),
 KEY idorganization_idx(idorganization)
)ENGINE=InnoDB DEFAULT CHARSET=utf8 ;

create table cpanel_user_roles (
 `idcpanel_user_roles` int NOT NULL AUTO_INCREMENT,
 `idorganization` int,
 `idcpanel_user` int,
 `roleid` varchar(100),
 `parentrole` varchar(100),
 PRIMARY KEY (`idcpanel_user_roles`),
 KEY idorganization_idx(idorganization),
 KEY idcpanel_user_idx(idcpanel_user)
)ENGINE=InnoDB DEFAULT CHARSET=utf8 ;

alter table notes add column idcpanel_user int default 0 ;
```

All the above mentioned DB changes are needed for this release.
- There is a new plugin being created and this needs be installed for managing the customer portal login
https://github.com/sQcrm/sqcrm/tree/master/plugins/CustomerPortalPermission

- Moved the sql connection to a different file
https://github.com/sQcrm/sqcrm/blob/master/config.php

- DB connection to its own file
https://github.com/sQcrm/sqcrm/blob/master/dbconn.php

- Fixed a small css issue for the checkbox 
https://github.com/sQcrm/sqcrm/blob/master/class/fields/fieldtypes/FieldType3.class.php

- Added a function `generate_random_string()` to generate the random string
https://github.com/sQcrm/sqcrm/blob/master/class/utils/CommonUtils.class.php#L287

- Added the `cpanl url` as constant
https://github.com/sQcrm/sqcrm/blob/master/includes/sqcrm.conf.inc.php

- Added the functions related to cpanel `activate_cpanel_login()`,`eventActivateCpanelLogin()`,`cpanel_login_activated()`,`send_cpanel_login_details()`
https://github.com/sQcrm/sqcrm/blob/master/modules/Contacts/Contacts.class.php

- Added the code to see if cpanel information is activated for the customer
https://github.com/sQcrm/sqcrm/blob/master/modules/Contacts/detail.php

- Added the right block option for activating the cpanel login for the customer
https://github.com/sQcrm/sqcrm/blob/master/view/detail_view_rightblock_actions.php

- Added the new image (icon) customer portal
https://github.com/sQcrm/sqcrm/blob/master/themes/images/customer.png

- Included plugins/js/i18n_message.js for the JS messages
https://github.com/sQcrm/sqcrm/blob/master/plugins/js/i18n_message.js

- Added `field type 141` for data display
https://github.com/sQcrm/sqcrm/blob/master/class/fields/CRMFields.class.php

- Removed the persistant object for setting and use the new instance 
https://github.com/sQcrm/sqcrm/blob/master/class/fields/fieldtypes/FieldType30.class.php

- Change the query to load the notes added from customer portal
https://github.com/sQcrm/sqcrm/blob/master/modules/Notes/Notes.class.php

**And finally the customer portal**
https://github.com/sQcrm/sqcrm/blob/master/cpanel