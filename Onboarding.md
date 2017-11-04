> "Donuts, what are they? What are donuts? Are they just a misinterpretation of a bagel? What are bagels? Why the hole? You see, someone must have put the hole there for a reason. Was it so they could make a kebab? So they could stick sticks through and make donut kebabs?" - Rahul Bachal

## "What is Donut?"

Donut Rewrite Site: Our stack is Python/Flask and MariaDB. This means you need to know Python, SQL, HTML, CSS, and JS. These languages were chosen because they are universally taught (CS1, CS121) and won't be disappearing in the near future. Donut is hosted on an Amazon AWS instance. 

Donut Legacy Site: Our stack is a PHP backend with a PostgreSQL database. A majority of scripting is in Perl, with a smaller amount in Python and bash.

Some terminology, Donut refers to the production site and Bagel refers to projects within Donut.

## New Accounts and Privileges - for devlead
 * Add new member to Github ASCIT organization
 * Add new member to Asana ASCIT organization
 * Create an account on the server, set a temporary password, add to usergroups (gives privileges)
```bash
adduser rengrenghello
usermod -a -G devteam rengrenghello
```
 * Add new members to devteam groups in the donut database. Only need to add into group 16 (current admins) and it will cascade and add them to the other relevant groups.
   * Log in to database. `INSERT INTO group_members_src VALUES (10135, 16);`
 * Add new members to the ASCIT organization on github

## New Accounts and Privileges - for new member
 * ssh into the server with the correct hostname
```
ssh rengrenghello@ec2-54-218-249-48.us-west-2.compute.amazonaws.com
```