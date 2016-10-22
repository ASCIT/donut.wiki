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

Reng's Version
```sql
CREATE TABLE members (
    user_id            INT(11)     NOT NULL AUTO_INCREMENT,
    uid                INT(7)      NOT NULL, 
    first_name         VARCHAR(32) NOT NULL,
    preferred_name     VARCHAR(32) DEFAULT NULL,
    middle_name        VARCHAR(32) DEFAULT NULL,
    last_name          VARCHAR(32) NOT NULL,
    email              VARCHAR(64) NOT NULL,
    phone              VARCHAR(32) DEFAULT NULL,
    gender             BIT         DEFAULT 0,
    gender_custom      VARCHAR(16) DEFAULT NULL,
    birthday           DATE        DEFAULT NULL,
    entry_year         YEAR(4)     DEFAULT NULL,
    graduation_year    YEAR(4)     DEFAULT NULL,
    msc                SMALLINT(4) DEFAULT NULL,
    building           VARCHAR(32) DEFAULT NULL, 
    room_num           INT         DEFAULT NULL,
    address            VARCHAR(64) DEFAULT NULL,
    city               VARCHAR(16) DEFAULT NULL,
    state              VARCHAR(16) DEFAULT NULL,
    zip                INT         DEFAULT NULL,
    country            VARCHAR(32) DEFAULT NULL,
    create_account_key CHAR(32)    DEFAULT NULL,
    PRIMARY KEY(user_id),
    UNIQUE(uid)
);

CREATE VIEW members_fullname AS
    SELECT user_id, 
        CONCAT(ISNULL(preferred_name, first_name), ' ', last_name) AS name
    FROM members;


-- Table of Caltech Options (option_type is either major or minor)
CREATE TABLE options (
    option_id   INT         NOT NULL AUTO_INCREMENT, 
    option_name VARCHAR(32) NOT NULL,
    option_type CHAR(5)     NOT NULL,
    PRIMARY KEY(option_id)
);

-- Many to many relationship between members and options
CREATE TABLE member_options (
    user_id   INT(11) NOT NULL,
    option_id TINYINT NOT NULL,
    PRIMARY KEY(user_id, option_id),
    FOREIGN KEY(user_id) REFERENCES members(user_id),
    FOREIGN KEY(option_id) REFERENCES options(option_id)
);

-- Directory privacies for which users can see directory entries
-- Looking at the last database, there should be none, all, users, caltech
CREATE TABLE privacies (
    priv_id   TINYINT      NOT NULL AUTO_INCREMENT,
    priv_name VARCHAR(16)  NOT NULL,
    priv_desc VARCHAR(128) NOT NULL,
    PRIMARY KEY(priv_id)
);

CREATE TABLE users (
    user_id                   INT(11)      NOT NULL,
    username                  VARCHAR(32)  NOT NULL, 
    last_login                DATETIME     DEFAULT NULL, 
    password_hash             VARCHAR(255) NOT NULL, 
    password_reset_key        CHAR(32)     DEFAULT NULL, 
    password_reset_expiration DATETIME     DEFAULT NULL, 
    priv_id                   TINYINT      NOT NULL,
    PRIMARY KEY(user_id),
    FOREIGN KEY(user_id) REFERENCES members(user_id),
    FOREIGN KEY(priv_id) REFERENCES privacies(priv_id),
    UNIQUE(username)
);

-- Debating whether to keep this or split into their component types
-- types are: house, committee, ascit, chouse, publication, devteam, other, 
-- (possibly also clubs go here idk why they'd need a donut thing)
CREATE TABLE organizations (
    org_id   SMALLINT    NOT NULL AUTO_INCREMENT,
    org_name VARCHAR(32) NOT NULL, 
    type     VARCHAR(16) NOT NULL,
    PRIMARY KEY(org_id),
    UNIQUE(org_name)
);

CREATE VIEW houses AS
    SELECT org_id, org_name FROM organizations WHERE type = 'house';

-- positions entity combined with offices relationship since positions was in
-- weak entity set with organizations.
-- this table will also include house membership. Possibly a bad life choice.
CREATE TABLE offices (
    org_id   SMALLINT    NOT NULL,
    position VARCHAR(32) NOT NULL,
    PRIMARY KEY(org_id, position),
    FOREIGN KEY(org_id) REFERENCES organizations(org_id)
);

CREATE TABLE permissions (
    perm_id     TINYINT     NOT NULL AUTO_INCREMENT, 
    perm_type   VARCHAR(16) NOT NULL, 
    perm_value  TINYINT     NOT NULL,
    PRIMARY KEY(perm_id),
    UNIQUE(perm_type, perm_value)
);

-- Many to many relationship between users and houses (multiple house membership)
-- Holds just house membership affiliations
CREATE VIEW house_membership AS
    SELECT user_id, org_id, position FROM houses NATURAL JOIN offices;

-- (org_id, position) primary key from offices with each row being a single permission that office gets.
-- possibly combine with something else idk. maybe a table of just permissions and their descriptions. I don’t think that’s too essential.
-- If position is flexible enough, maybe permissions can be associated with just positions rather than the full office.
CREATE TABLE office_permissions (
    org_id   SMALLINT    NOT NULL, 
    position VARCHAR(32) NOT NULL,  
    perm_id  TINYINT     NOT NULL,
    PRIMARY KEY(org_id, position),
    FOREIGN KEY(org_id, position) REFERENCES offices(org_id, position),
    FOREIGN KEY(perm_id) REFERENCES permissions(perm_id)
);

CREATE TABLE office_assignments (
    org_id     SMALLINT    NOT NULL, 
    position   VARCHAR(32) NOT NULL, 
    user_id    INT(11)     NOT NULL, 
    start_date DATE        DEFAULT NULL, 
    end_date   DATE        DEFAULT NULL,
    PRIMARY KEY(org_id, position),
    FOREIGN KEY(org_id, position) REFERENCES offices(org_id, position),
    FOREIGN KEY(user_id) REFERENCES members(user_id)
);
```