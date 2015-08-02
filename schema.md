v0 Target Functionality:
- [ ] Upload student data from registar files
- [ ] Students can register an account with UID, info
- [ ] Groups and Houses
- [ ] Directory Search works
- [ ] Users have privileges
- [ ] Admin users can be made
- [ ] RAs can make an account
- [ ] Rotation page for RAs


<h3>Basic User Tables</h3>
```sql
CREATE TABLE students (
    student_id int(11) NOT NULL AUTO_INCREMENT, # Primary Key
    uid CHAR(7) NOT NULL,  # Unique
    last_name varchar(255) NOT NULL, 
    first_name varchar(255) NOT NULL,
    middle_name varchar(255), 
    email varchar(255) NOT NULL,
    birthday date DEFAULT NULL,
    entry_year year(4) DEFAULT NULL,
    graduation_year year(4) DEFAULT NULL,  
    PRIMARY KEY (student_id),
    UNIQUE KEY uid (uid)
);

CREATE TABLE users(
    student_id int(11) NOT NULL  # Primary Key, Foreign Key to students(student_id)
    username       # Unique
    password_hash
    creation_date
    modified_date
    PRIMARY KEY (student_id)
    FOREIGN KEY (studentrid) REFERENCES students(student_id)
);
```