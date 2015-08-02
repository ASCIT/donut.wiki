v0 Target Functionality:
- [ ] Upload student data from registar files
- [ ] Students can register an account with UID, info
- [ ] Groups and Houses
- [ ] Users have privileges
- [ ] Admin users can be made
- [ ] RAs can make an account
- [ ] Rotation page for RAs
- [ ] Directory Search works

<h3>Basic User Tables</h3>
```sql
CREATE TABLE 'students' (
    'student_id' int(11) NOT NULL AUTO_INCREMENT, # Primary Key
    'uid' int(7) NOT NULL,             # Unique
    last_name , 
    first_name ,
    middle_name , 
    email ,
    birthday ,
    entry_year ,
    graduation_year ,  
    PRIMARY KEY ('student_id'),
)

users
    student_id     # Primary Key, Foreign Key to students(student_id)
    username       # Unique
    password_hash
    creation_date
    modified_date
```