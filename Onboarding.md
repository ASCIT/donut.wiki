> "Donuts, what are they? What are donuts? Are they just a misinterpretation of a bagel? What are bagels? Why the hole? You see, someone must have put the hole there for a reason. Was it so they could make a kebab? So they could stick sticks through and make donut kebabs?" - Rahul Bachal

## "What is Donut?"

Some terminology, **Donut** refers to the production site and **Bagel** refers to projects within Donut.

**Donut Rewrite Site:** Our stack is Python/Flask and MariaDB. This means you need to know Python, SQL, HTML, CSS, and JS. These languages were chosen because they are universally taught (CS1, CS121) and won't be disappearing in the near future. Donut is hosted on an Amazon AWS instance. 

**Donut Legacy Site:** Our stack is a PHP backend with a PostgreSQL database. A majority of scripting is in Perl, with a smaller amount in Python and bash.


## General Onboarding
 * Add new member to Github ASCIT organization and the relevant teams
 * Add new member to Asana ASCIT organization

## New Accounts and Privileges - Donut Legacy

  * Create an account on the server, set a temporary password, add to usergroups (gives privileges). The following is with the fictitious new user `rengrenghello`.
    ```bash
    sudo adduser rengrenghello
    usermod -a -G devteam rengrenghello
    ```
    * Try logging in at `ssh rengrenghello@donut.caltech.edu`.
    * Change your password with the `passwd` command.
  * Add new members to devteam groups in the donut database.
    * Log in to database. `INSERT INTO group_members_src VALUES (inum, 16);`
    * Note: Only need to add into group 16 (current admins) and it will cascade and add them to the other relevant groups.
  * Add new members to newsgroups (devteam mailing list).
    * Go to donut.caltech.edu, click on Newsgroups, choose Devteam, Submit an Application. The newsgroup administrator should accept the application.

## New Accounts and Privileges - Donut Rewrite
 * Set up your dev environment: https://github.com/ASCIT/donut#setting-up-your-environment
 * ssh into the server with the correct hostname
```
ssh rengrenghello@ec2-54-218-249-48.us-west-2.compute.amazonaws.com
```