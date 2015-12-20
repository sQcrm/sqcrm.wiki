## Change log for V-0.7

Please read carefully before upgrading sQcrm. For a fresh installation you may ignore this. 

In the V-0.7 we have implemented some cool features and also deprecated some of the code.
The new additions are

- Support of emoji for entity notes.
- Support of sending nudge email and activity stream using `@`
- Added constraints on user name while adding or editing an user in the system. The allowed user name rule is now
 - Min length 3 char and max length 15 char
 - Only alphanumeric and underscore is allowed for the user name
 - As before it will not allow duplicate user name.

### There has been some small database change 
- Added a new entry in `emailtemplate` table to support nudge email.
- Updated the `fields` table to update the user name validation rule.

The SQL statements are 
```sql
insert into emailtemplate
(subject,bodyhtml,name,sendername,senderemail,iduser,language)
values
(
'You have been mentioned on [module_name] note',
'[firstname],<br />
You have been mentioned in the following note by [user_name] on a [module_name] <br /><br />
[notes_content] <br /><br />
[view_url]
',
'send_notes_user_mentioned_email',
'sQcrm.com',
'donot_reply@sQcrm.com',
'1',
'en_US'
) ;

update fields set
field_validation = '{"required":true,"minlength":3,"maxlength":15,"alphaNumericUnderscore":true,"unique":true}'
where idfields = 1 ;
```

### A new field type was added `Field Type 200`
This is a text area and using 
- `:` while typing will allow us to select a emoji.
- `@` will allow to select an user from the crm.
- This is implemented on note section for the entity.

In addition to the above changes some small bugs were fixed and also some changes were done the Note module.
- Removed the option of `load more` for a note and it will load all the notes at a time or in other words there will be no pagination.
- For long notes earlier it was not showing the entire note but had an option to load the entire note was there.
This is now changed and it will load the entire note.
- While adding a new note earlier it used to reload the notes using Ajax, this has been changed and now the newly added note will be just prep-ended on the note view section and then by avoiding additional query and Ajax call.


The file changes/additions are as

**Changed the function `get_js_form_validation()` to support alphanumeric validation rule for form add/edit**
- https://github.com/abhikchakraborty/sqcrm/blob/master/class/fields/CRMFields.class.php#L118

**Added 3 new jquery plugins**
- https://github.com/abhikchakraborty/sqcrm/blob/master/js/jquery/plugins/autogrow.js
- https://github.com/abhikchakraborty/sqcrm/blob/master/js/jquery/plugins/jquery.textcomplete.js
- https://github.com/abhikchakraborty/sqcrm/blob/master/js/jquery/plugins/emoji.js

**Included the new jquery plugins on jquery header**
- https://github.com/abhikchakraborty/sqcrm/blob/master/includes/jquery.header.inc.php

**Added new field type 200**
- https://github.com/abhikchakraborty/sqcrm/blob/master/class/fields/fieldtypes/FieldType200.class.php

**Changed User class**
- Added a new method `get_active_users()` https://github.com/abhikchakraborty/sqcrm/blob/master/modules/User/User.class.php#L98
- Modified the method `eventAddRecord()` and `eventEditRecord` to fix a small bug
https://github.com/abhikchakraborty/sqcrm/blob/master/modules/User/User.class.php#L118
https://github.com/abhikchakraborty/sqcrm/blob/master/modules/User/User.class.php#L174
- Modified `set_user_crm_privileges()` to allow multiple profiles associated with an user tole.
https://github.com/abhikchakraborty/sqcrm/blob/master/modules/User/User.class.php#L354

**Changed the Note class**
- Almost all the methods got changed and in addition some new methods are added, hence its better to upgrade to the newer one https://github.com/abhikchakraborty/sqcrm/blob/master/modules/Notes/Notes.class.php

**Changed the Note view file**
- The changes were done to support multiple things and deprecate few as mentioned earlier, its better to upgrade to the newer one https://github.com/abhikchakraborty/sqcrm/blob/master/view/detail_view_notes.php

**add.php and edit.php on User module**
- added the support for alphanumeric and underscore jquery validator rule 
- https://github.com/abhikchakraborty/sqcrm/blob/master/modules/User/add.php#L95
- https://github.com/abhikchakraborty/sqcrm/blob/master/modules/User/edit.php#L107

**Added a random string as param for ajax call for loading home page calendar to avoid showing data from cache even if a new record is added**
- https://github.com/abhikchakraborty/sqcrm/blob/master/view/homepage_calls_and_events.php

**Small bug fix on role add/edit**
- https://github.com/abhikchakraborty/sqcrm/blob/master/modules/Settings/roles_add.php
- https://github.com/abhikchakraborty/sqcrm/blob/master/modules/Settings/roles_edit.php

**Emoji images**
- https://github.com/abhikchakraborty/sqcrm/tree/master/themes/images/emoji-pngs

**Activity feed to nudge**
- Added the ability to send activity feed for mentioned user on entity note using `@`, the function changed 
https://github.com/abhikchakraborty/sqcrm/blob/master/class/livefeed/LiveFeedDisplay.class.php#L90