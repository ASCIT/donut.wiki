## Student data from the Registrar
Ask the Registrar to export the list of undergrad students to import into Donut.
It is a TSV file with the following columns:
```
"FULL_NAME"	"LAST_NAME"	"FIRST_NAME"	"MIDDLE_NAME"	"UID"	"GENDER"	"BIRTH_DATE"	"OPTION"	"OPTION2"	"YOS"	"MSC"	"PHONE_NUMBER"	"EMAIL"	"LINE1"	"LINE2"	"LINE3"	"CITY"	"STATE"	"ZIP"	"COUNTRY"	"HOUSE_AFFILIATION_1"	"HOUSE_AFFILIATION_2"	"HOUSE_AFFILIATION_3"	"NICK_NAME"
```
It can be imported with the following script (supposing the file is named `ascit_200911.txt`):
```
donut/modules/directory_search/utils/import_registrar.py ascit_200911.txt
```
Check that the data (both new and existing students) looks alright in dev!
Then import the data to the prod environment by running the script again with `-e prod` added to the end.

## Update `ug-*` groups

Once the new student data is imported, update the memberships of the `ug` and `ug-*` groups with the following script:
```
donut/modules/directory_search/utils/update_ug_groups.py
```
As before, check the data in dev, and then run again with `-e prod`.

TODO: other steps