## Change log for V-0.8
Please read carefully before upgrading sQcrm. For a fresh installation you may ignore all the steps.

In this release we have the following major changes and implementations are 

1. Upgrading Javascript/Jquery/Bootstrap plugins

2. Adding a new module sharing rule `Only Me`

3. Allow users other than admin to change their own profile image.

4. Bug fixes and miscellaneous changes

### Upgrading Javascript/Jquery/Bootstrap plugins
The upgrade was done mostly on the Jquery plugins used for Bootstrap related elements like modal etc.
The file changed are
- https://github.com/abhikchakraborty/sqcrm/blob/master/themes/bootstrap/js/bootstrap.js

- https://github.com/abhikchakraborty/sqcrm/blob/master/themes/bootstrap/js/bootstrap.min.js

- https://github.com/abhikchakraborty/sqcrm/blob/master/themes/bootstrap/js/bootstrap-alert.js

- https://github.com/abhikchakraborty/sqcrm/blob/master/themes/bootstrap/js/bootstrap-modal.js

- https://github.com/abhikchakraborty/sqcrm/blob/master/includes/bootstrap.footer.inc.php

We removed the following plugin
- themes/bootstrap/js/bootstrap-dropdown.js

### Adding a new module sharing rule `Only Me`
Currently in sQcrm we do not have a module sharing rule which means only for the record owner irrespective of the user's hierarchy. We have a sharing rule called `Private` however this will allow the top level users to access the data from the users within the hierarchy. The `Private` refers to within the hierarchy. Now a new sharing rule has been introduced called `Only Me` and it does not care about the hierarchy meaning if a module sharing rule is set as `Only Me` then the data is only accessible by the data creator. This makes sense for some modules where data is explicitly meant for the creator example is the Queue module where one user creates his/her own queue of data to be worked on and even top level user does not have anything to do with it.

For this feature there is a minor DB change and need to execute the following queries for the upgrade as
```sql
insert into datashare_standard_permission 
(permission_name,description)
values
('Only Me','No hierarchy rule is applied and only the record owner can view/edit/delete') ;

update module_datashare_rel set permission_flag = 5 where idmodule = 18 ;
```
The file changes are as
- https://github.com/abhikchakraborty/sqcrm/blob/master/class/core/CRMActionPermission.class.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/class/fields/fieldtypes/FieldType15.class.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/modules/Queue/Queue.class.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/popups/change_assignedto_modal.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/view/add_view_form_fields.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/view/edit_view_form_fields.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/view/queue_entry_related.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/view/queue_view.php

### Allow users other than admin to change their own profile image
Currently in sQcrm only admin user can change the user information from the setting page. We want to provide some leverage for the users other than admin to be able to change some basic information. In this release we have added the feature where non admin user can change their profile image.
The file changed are
- https://github.com/abhikchakraborty/sqcrm/blob/master/includes/pagetop.inc.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/js/common.js

- https://github.com/abhikchakraborty/sqcrm/blob/master/js/i18n_message.js

- https://github.com/abhikchakraborty/sqcrm/blob/master/modules/User/User.class.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/popup_modal.php


### Bug fixes and miscellaneous changes
There were couple of bug fixes done which appeared after some changes in the core ex: changing the field type 15 to check if the module sharing rule is `Only Me` then do not display `Group` drop-down option for the `Assigned To` 
After the changes there were some minor bugs appeared which got fixed.
In addition the JavaScript plugin updates created some issues and we removed some of the library which are not in use.
Also the bootstrap upgrade fixed the modal pop-up fade in effect, however some of the modal were not using the animation effect and added the appropriate CSS class to fix those.

For this there were a lot of file got changed and here are the list

- https://github.com/abhikchakraborty/sqcrm/blob/master/class/fields/fieldtypes/FieldType102.class.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/class/fields/fieldtypes/FieldType11.class.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/class/fields/fieldtypes/FieldType130.class.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/class/fields/fieldtypes/FieldType131.class.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/class/fields/fieldtypes/FieldType132.class.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/class/fields/fieldtypes/FieldType133.class.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/class/fields/fieldtypes/FieldType141.class.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/class/fields/fieldtypes/FieldType142.class.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/class/fields/fieldtypes/FieldType143.class.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/class/fields/fieldtypes/FieldType160.class.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/class/fields/fieldtypes/FieldType166.class.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/class/fields/fieldtypes/FieldType170.class.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/class/fields/fieldtypes/FieldType180.class.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/modules/Settings/group_list.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/modules/Settings/profile_details.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/modules/Settings/profile_list.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/js/lineitem.js

- https://github.com/abhikchakraborty/sqcrm/blob/master/view/add_view_line_items.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/view/customfield_view.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/view/edit_view_line_items.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/view/import_step2_view.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/view/listview.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/view/related_listview_entry.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/view/reportlist_view.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/view/tax_settings_view.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/js/i18n_message.js

- https://github.com/abhikchakraborty/sqcrm/blob/master/message.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/modules/Settings/index.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/modules/User/login.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/popups/convert_lead_modal.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/view/queue_entry_related.php

- https://github.com/abhikchakraborty/sqcrm/blob/master/view/queue_view.php

