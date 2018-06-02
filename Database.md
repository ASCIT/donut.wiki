> "Hello noobs and doobs. It is I, Sir Rahul of Donut. It is my utmost dismality to welcome you to the team of devs and of masters of artful literature. Please feel free to ping me anytime regarding sweet bagels with a hole." - Rahul Bachal, December 17, 2017

## Using the Database
The database has three users with three levels of power `ascit`, `devel`, and `root`. There are three databases: `donut`, `donut_dev`, and `donut_test`. `donut` is the live database used by the site. `donut_dev` is used by the devteam for development purposes. `donut_test` is used during testing.

### Command Line

* ```mysql -u <user> -p <database>``` to log in (`-p` denotes prompt for password)
* ```show databases;``` to show the databases.
* ```use donut_dev;``` to use the donut_dev database.
* ```show tables;``` to show all the tables in a database.
* ```mysql -u <user> -p <database> < file.sql``` to run the SQL script file.sql

## Legacy Site command line
```psql ascit devel```

## Schema Design
* [Schema Outline](https://docs.google.com/document/d/102fWgrVsm817Eku9y5tGiYJSIoTTcDzX9vIy3sSGPFc/edit?usp=sharing)