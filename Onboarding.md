> "Donuts, what are they? What are donuts? Are they just a misinterpretation of a bagel? What are bagels? Why the hole? You see, someone must have put the hole there for a reason. Was it so they could make a kebab? So they could stick sticks through and make donut kebabs?" - Rahul Bachal

## "What is Donut?" - Rahul

Our stack is Python/Flask and MariaDB. This means you need to know the languages Python, SQL, HTML, CSS, and JS. These languages were chosen because they are universally taught (CS1, CS121) and won't be disappearing in the near future. Donut will be hosted on an Amazon AWS instance. 

Some terminology, Donut refers to the production site and Bagel refers to projects within Donut.

## New Accounts and Privileges - for devlead
 * Create an account on the server, set a temporary password, add to usergroups (gives privileges)
```bash
useradd rengrenghello
passwd rengrenghello
usermod -a -G devteam rengrenghello
```
 * and give ssh access (what commands?)
 * Add new members to certain tables (which tables?)
 * etc.

## New Accounts and Privileges - for new member
 * ssh into the server with the correct hostname
```
ssh rengrenghello@ec2-54-218-249-48.us-west-2.compute.amazonaws.com
```