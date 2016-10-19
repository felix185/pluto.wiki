The Java code works with a SQLite 3 database. This is setup as following.

## File name and location
Currently, the application searches for "pluto.db" in the home folder of the java web container, in our case (Tomcat) is this the bin folder.

## Database set-up
The database has the following tables and views:

`CREATE TABLE activities (id INT PRIMARY KEY, description VARCHAR(255), eMail VARCHAR(255), timestamp LONG);`

`CREATE TABLE laundryIcons (id INTEGER PRIMARY KEY, url VARCHAR(255), description VARCHAR(3000), name VARCHAR(255));`

`CREATE TABLE tags (id INTEGER PRIMARY KEY, name VARCHAR(255));`

`CREATE TABLE iconTags (tagID INTEGER, iconID INTEGER);`

`CREATE VIEW laundryIconView AS SELECT icon.url AS url, icon.name AS name, icon.description AS description, GROUP_CONCAT(tags.name) AS tags FROM laundryIcons AS icon JOIN iconTags ON icon.id = iconTags.iconID JOIN tags ON iconTags.tagID = tags.id GROUP BY icon.id;`

## Database distribution
We will add the database file to this repo soon.