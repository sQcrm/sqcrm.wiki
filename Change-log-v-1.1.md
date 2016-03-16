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

