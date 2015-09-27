v0.1.0 Target Functionality:
- [ ] Upload student data from registar files
- [ ] Students can register an account with UID, info
- [ ] Groups and Houses
- [ ] Directory Search works
- [ ] Users have privileges
- [ ] Admin users can be made
- [ ] RAs can make an account
- [ ] Rotation page for RAs

<h3>Registrar Upload script specifications</h3>
- ```upload_registrar.py ascit_2015.txt```
- [ ] Be able to work on the same file twice
- [ ] Insert new members (UID doesn't exist in db)
- [ ] Update old members (UID does exist in db)
- [ ] Handle case of person without UID (Probably should report this to stdout.)
      And other null cases. (See schema to check which columns are NOT NULL).
- [ ] Make the script easy to modify (since the schema is not set in stone)
- [ ] Initially test on sample data (Feel free to add fake test cases)
- [ ] Test on Fall 2015 data. (DO NOT COMMIT actual data to git)

<h3>Housing Upload script specifications</h3>
- ```upload_housing.py housing_2015.txt```


<h3>Basic User Tables</h3>
```sql
DROP TABLE IF EXISTS members;
CREATE TABLE members (
    member_id int(11) NOT NULL AUTO_INCREMENT, -- Primary Key
    uid char(7) NOT NULL,  -- Unique
    last_name varchar(255) NOT NULL, 
    first_name varchar(255) NOT NULL,
    middle_name varchar(255), 
    email varchar(255) NOT NULL,
    phone varchar(64) DEFAULT NULL,
    gender enum('m', 'f') DEFAULT NULL, -- Question: are there PC options we need to add?
    birthday date DEFAULT NULL,
    entry_year year(4) DEFAULT NULL,
    graduation_year year(4) DEFAULT NULL, -- Question: does this 1-to-1 denote year of school (frosh, soph)
    msc smallint(6) DEFAULT NULL,
    building varchar(32) DEFAULT NULL,
    room_num smallint(6) DEFAULT NULL,
    is_abroad bool DEFAULT 0,
    major varchar(16) DEFAULT NULL,
    major2 varchar(16) DEFAULT NULL,
    address varchar(255) DEFAULT NULL, -- Someone confirm how big this varchar should be.
    city varchar(64) DEFAULT NULL,
    state varchar(64) DEFAULT NULL,
    zip varchar(9) DEFAULT NULL,
    country varchar(64) DEFAULT NULL, 
    create_account_key char(32) DEFAULT NULL,
    PRIMARY KEY (member_id),
    UNIQUE KEY uid (uid)
);

DROP TABLE IF EXISTS users;
CREATE TABLE users(
    member_id int(11) NOT NULL,  -- Primary Key, Foreign Key to students(student_id),
    username varchar(32) NOT NULL,    -- Unique
    creation_date datetime DEFAULT CURRENT_TIMESTAMP,
    last_login datetime DEFAULT NULL,
    password_hash varchar(255) NOT NULL,
    password_reset_key char(32) DEFAULT NULL,
    password_reset_expiration datetime DEFAULT NULL,
    PRIMARY KEY (member_id),
    FOREIGN KEY (member_id) REFERENCES members(member_id),
    UNIQUE KEY username (username)
);
```

<h3>Houses</h3>
```sql
CREATE TABLE houses(
    house_id INT(11) NOT NULL,
    house_name VARCHAR(32) NOT NULL,
    PRIMARY KEY (house_id)
);

CREATE TABLE house_membership(
    house_id INT(11) NOT NULL,
    member_id INT(11) NOT NULL,
    membership_type ENUM('Full Member', 'Social Member', 'Associate Member', 
                         'Resident Associate', 'Faculty Associate') NOT NULL,
    membership_date DATETIME,
    FOREIGN KEY (house_id) REFERENCES houses(house_id),
    FOREIGN KEY (member_id) REFERENCES members(member_id)
);
```