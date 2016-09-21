## Change log for V-1.8

Please read carefully before upgrading sQcrm. For a fresh installation you may ignore this. 

In this release we made a breaking change for the security. Now all the sensitive information should be stored as environment variable and for this purpose we have used the library [phpdotenv](https://github.com/vlucas/phpdotenv)

So no DB credential will be directly written on the config or no API KEY etc will be on config file, instead they will be stored in the form of environment variable and for this you need to create the `.env` file inside the root of the project folder. Please read our installation [documentation](http://www.sqcrm.com/documentation/post-download-setup.html) on how to create the `.env` file and add the values there.

In addition we have done some bug fixes and added a new field type called `Twitter Field Type` and a plugin to load the tweet time line

The main changes and implementations are

### Support of .env

https://github.com/sQcrm/sqcrm/blob/master/config.php
- Loaded the library to read environment variables and minor fixes

https://github.com/sQcrm/sqcrm/blob/master/dbconn.php
- Use function `getenv()` to read db credential from `.env` file read by `phpdotenv` lib

https://github.com/sQcrm/sqcrm/blob/master/plugins/EmailerSendWithUs/EmailerSendWithUs.class.php
- Use function getenv() to read the api key from .env

https://github.com/sQcrm/sqcrm/blob/master/plugins/FullContact/FullContact.class.php
- Use function getenv() to read the api key from .env

https://github.com/sQcrm/sqcrm/blob/master/.gitignore
- Added the new file for ignore list of GIT

https://github.com/sQcrm/sqcrm/blob/master/class/phpdotenv/
- PHP library to lead the `.env` file

https://github.com/sQcrm/sqcrm/blob/master/env.sample
- env sample file needed for the application


### Twitter field type

https://github.com/sQcrm/sqcrm/blob/master/class/fields/fieldtypes/FieldType210.class.php
- Added the support for the new field type

https://github.com/sQcrm/sqcrm/blob/master/class/fields/CustomFields.class.php
- Changes done on `CustomFields::eventAddCustomField()` for new entry

https://github.com/sQcrm/sqcrm/blob/master/popups/add_custom_field_modal.php
- Added the entry point for new field type on add form

https://github.com/sQcrm/sqcrm/blob/master/themes/images/twitter.png
- image for the field type add form


### Plugin twitter timeline

https://github.com/sQcrm/sqcrm/blob/master/plugins/TwitterTimeline/
- Plugin folder

### Amount field type currency symbol issue

https://github.com/sQcrm/sqcrm/blob/master/class/fields/fieldtypes/FieldType30.class.php
- Used `input-group-addon` for symbol display

### Website field type format issue

https://github.com/sQcrm/sqcrm/blob/master/class/fields/fieldtypes/FieldType8.class.php
- Fixed the formatting part.

