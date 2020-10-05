## Functionality
- Post feedback to BoD, ARC, devteam groups
- 

## SQL Tables
In `feedback.sql`:
### complaint_info
|Column|Type|Comments|
|------|----|--------|
|complaint_id | INT(11)| PK |
|subject | VARCHAR(50)| |
|resolved | BOOLEAN | |
|uuid | BINARY(16) | |
|org | INT(11) | |
|ombuds | BOOLEAN | |