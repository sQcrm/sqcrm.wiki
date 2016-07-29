## Change log for V-1.6

Please read carefully before upgrading sQcrm. For a fresh installation you may ignore all the steps.

In this current release we have mostly done UI related changes and mostly upgrading the plugins for 
data display.

The major implementations are

### Ability to set the plugin permission

Prior this release there is no permission associated with the plugins, this could be accessed by any user who has the respective module view permission.

This was changed in the current release and the idea is to allow plugin access to the users who are meant to use it.
Once a plugin is installed it could be only accessed by the admin user(s) unless permission is set from the setting page.
For example we may want the Customer Support Plugin to be used only by designated users and this could only be done by the 
plugin permission instead of letting it accessed by everyone.

The DB changes for this feature is as

```sql
create table plugins_permissions (
 idplugins_permissions int NOT NULL AUTO_INCREMENT,
 name varchar(100),
 type tinyint(1),
 PRIMARY KEY (`idplugins_permissions`),
 key name_idx(`name`)
)engine=innodb DEFAULT CHARSET=utf8;

create table plugins_permissions_attributes (
  idplugins_permissions_attributes int NOT NULL AUTO_INCREMENT,
  idplugins_permissions int,
  iduser int default 0,
  idrole varchar(255),
  PRIMARY KEY (`idplugins_permissions_attributes`),
  key iduser_idx(`iduser`),
  key idrole_idx(`idrole`),
  key idplugins_permissions_idx(idplugins_permissions)
)engine=innodb DEFAULT CHARSET=utf8;
```

The file changes done as 

- https://github.com/sQcrm/sqcrm/tree/master/js/i18n_message.js

added js variable for the button string

- https://github.com/sQcrm/sqcrm/tree/master/view/plugin_settings_view.php

replaced the static string with JS variable

- https://github.com/sQcrm/sqcrm/tree/master/class/core/CRMPluginPermission.class.php

new object for core of the plugin permission

- https://github.com/sQcrm/sqcrm/tree/master/class/core/CRMPluginBase.class.php

changes done on load_active_plugins() to load plugins based on permissions

- https://github.com/sQcrm/sqcrm/tree/master/modules/Settings/PluginSettings.class.php

added/modified methods 

`eventDeactivatePlugin()`
`eventGetPluginPermissionsData()`
`eventUpdatePluginPermission()`
`clean_plugin_permissions()`
`get_activated_plugins()`


- https://github.com/sQcrm/sqcrm/tree/master/modules/Settings/Roles.class.php

new method added `get_all_roles()`

- https://github.com/sQcrm/sqcrm/tree/master/modules/User/User.class.php

modified method `get_active_users()`


### Update plugin core to support multiple plugin

Prior this release it was possible to have the different plugin function with a single plugin code.
However it was not sufficient and was lacking some important core features. In this release we made some
significant change within the plugin core which includes addition of new methods for the plugin and deprecated
few.

Now we can use the plugin same plugin to serve as listview plugin and detail view plugin
See your documentation section for the same http://www.sqcrm.com/documentation/plugins.html

The changes are listed below 

- https://github.com/sQcrm/sqcrm/tree/master/ class/core/CRMPluginBase.class.php

changes in the core to separate the position of the plugin based on type and now is accepted as array.

New methods added 

`set_detail_view_plugin_position()`

`get_detail_view_plugin_position()`

`set_list_view_plugin_position()`

`get_list_view_plugin_position()`

deprecated methods

`set_plugin_position()`

`get_plugin_position()`

- https://github.com/sQcrm/sqcrm/tree/master/class/core/CRMPluginProcessor.class.php

Modified the processor to check the position from array instead of integer comparison,methods modified 

`process_detail_view_plugin()`

`process_detail_view_tab_plugin()`

`process_listview_action_plugin()`

- https://github.com/sQcrm/sqcrm/tree/master/includes/modules.footer.inc.php

added the position as a part of request param while calling the JS function to load the plugin

so that the position is available on the plugin part and appropriate action could be taken.

The javascript functions modified are

`load_detail_view_plugin()`

`process_detail_view_tab_plugin()`

`load_list_view_action_plugin()`

- https://github.com/sQcrm/sqcrm/tree/master/plugins/CustomerPortalPermission/CustomerPortalPermission.class.php

changed to set the position as array with the new core changes

- https://github.com/sQcrm/sqcrm/tree/master/plugins/FullContact/FullContact.class.php

changed to set the position as array with the new core changes

- https://github.com/sQcrm/sqcrm/tree/master/plugins/HelloWorld/HelloWorld.class.php

changed to set the position as array with the new core changes

- https://github.com/sQcrm/sqcrm/tree/master/plugins/HelloWorld/test.php

used the position to illustrate how it works

- https://github.com/sQcrm/sqcrm/tree/master/plugins/HelloWorld/view/plugin_view.php

Used the position in the view for different form and text presentation 

- https://github.com/sQcrm/sqcrm/tree/master/plugins/InvoicePaymentPlugin/InvoicePaymentPlugin.class.php

changed to set the position as array with the new core changes

- https://github.com/sQcrm/sqcrm/tree/master/plugins/ListviewAction/ListviewAction.class.php

changed to set the position as array with the new core changes


### Send With Us Plugin

This plugin servers 2 types of plguin feature

- list view plugin to send email to selected contacts with a predefined template created on `sendwithus` login

- gives the log of the email activity via the detail view plugin feature

The file changes are

- https://github.com/sQcrm/sqcrm/tree/master/plugins/EmailerSendWithUs/
