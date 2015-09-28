Note: I will probably delete this page after moving stuff into pull requests.
(Maybe I'll rename it something else, since it maybe not be a bad idea to
sketch specifications on the wiki before moving it to a pull request).

v0.1.0 Target Functionality:
- [ ] Upload student data from registar files
- [ ] Students can register an account with UID, info
- [ ] Groups and Houses
- [ ] Directory Search works
- [ ] Users have privileges
- [ ] Admin users can be made
- [ ] RAs can make an account
- [ ] Rotation page for RAs

<h3>Housing Upload script specifications</h3>
- ```upload_housing.py housing_2015.txt```

Note: design for SQL not in sql branch goes here. (If you add to sql branch, remove from here.)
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