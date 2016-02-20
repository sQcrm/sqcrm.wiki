## Change log for V-1.0

Please read carefully before upgrading sQcrm. For a fresh installation you may ignore all the steps.

In this release we have the following major changes and implementations are 

1. Allowing more currency settings

2. Full Contact Plugin


### Allowing more currency settings
Prior this release we had very limited currency options. In this release we had added more currency options and almost all the major currency across the globe.

The file changed are
- `eventAjaxUpdateCurrencySettings` function in https://github.com/sQcrm/sqcrm/blob/master/modules/Settings/CRMGlobalSettings.class.php

- Created a new config for the currency settings https://github.com/sQcrm/sqcrm/blob/master/modules/Settings/currency.conf.inc.php

- The view file for the currency settings https://github.com/sQcrm/sqcrm/blob/master/view/currency_settings_view.php

- For this changes it's better to have higher php version and some settings as
 - `magic_quotes_gpc` setting is off http://php.net/manual/en/security.magicquotes.disabling.php
 - have the PHP version >=5.4
 - mysql is set to utf-8 , its already doing on the config.php using Doctrine DBAL.


### Full Contact Plugin
This is a plugin which could be activated if needed. Now the plugin would need an API key from [FullContact API](https://www.fullcontact.com/developer/)

In sQcrm this plugin will let us know the Contact and Organization's social information.

You can place the api key directly on https://github.com/sQcrm/sqcrm/blob/master/plugins/FullContact/FullContact.class.php#L15

However we would suggest to create a file called `config.json` and place it under https://github.com/sQcrm/sqcrm/tree/master/plugins/FullContact

The json file needs the content as
```json
{
  "apiKey":"your api key"
}
```
This is recommended so that any upgrade of the plugin could be done easily and your config remains unchanged.

The new plugin added as https://github.com/sQcrm/sqcrm/tree/master/plugins/FullContact

In addition we did some small fixes and improvements as

- Fixed a small issue `get_contact_emails()` on https://github.com/sQcrm/sqcrm/blob/master/modules/Contacts/Contacts.class.php

- Added the code to load the module information object on https://github.com/sQcrm/sqcrm/blob/master/plugins.php
