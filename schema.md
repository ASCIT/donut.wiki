v0 Target Functionality:
- Upload student data from registar files
- Students can register an account with UID, info
- Directory search works
- Users have privileges
- Admin users can be made
- RAs can make an account
- Rotation page for RAs

Basic User Tables <br>
```
students
    student_id    # Primary Key
    uid           # Unique
    last_name
    first_name
    middle_name
    email 
    birthday
    

users
    user_id       # Primary Key
    student_id    # Foreign Key to students(student_id)
    username
    password
    creation_date
    crypt_version # Idk if we'll need this. But if we need to change versions.
    modified_date
```