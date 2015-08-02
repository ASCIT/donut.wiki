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
```
students
    student_id    # Primary Key
    uid           # Unique
    last_name
    first_name
    middle_name
    email 
    birthday
    entry_year
    graduation_year  
    

users
    user_id       # Primary Key
    student_id    # Foreign Key to students(student_id)
    username
    password
    creation_date
    crypt_version # Idk if we'll need this. But if we need to change versions.
    modified_date
```