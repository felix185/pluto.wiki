The Java code works with a SQLite 3 database. This is setup as following.

## File name and location
Currently, the application searches for "pluto.db" in the home folder of the java web container, in our case (Tomcat) is this the bin folder.

## Database set-up
The database has the following tables and views:

`CREATE TABLE activities (id INTEGER PRIMARY KEY, description VARCHAR(255), eMail VARCHAR(255), timestamp LONG);`

`CREATE TABLE laundryIcons (id INTEGER PRIMARY KEY, url VARCHAR(255), description VARCHAR(3000), name VARCHAR(255));`

`CREATE TABLE tags (id INTEGER PRIMARY KEY, name VARCHAR(255));`

`CREATE TABLE iconTags (tagID INTEGER, iconID INTEGER);`

`CREATE VIEW laundryIconView AS SELECT icon.url AS url, icon.name AS name, icon.description AS description, GROUP_CONCAT(tags.name) AS tags FROM laundryIcons AS icon JOIN iconTags ON icon.id = iconTags.iconID JOIN tags ON iconTags.tagID = tags.id GROUP BY icon.id;`

`CREATE TABLE Recipes (id INTEGER PRIMARY KEY, title VARCHAR(255), author VARCHAR(255), text VARCHAR(3000));`

`CREATE TABLE Ingredients (id INTEGER PRIMARY KEY, name VARCHAR(255));`

`CREATE TABLE recipes_ingredients (recipe_id INTEGER, ingredient_id INTEGER, amount VARCHAR(255));`

`CREATE VIEW RecipeView AS SELECT
 id, title, author, text, GROUP_CONCAT(ingre, ';') AS ingredients FROM
 (SELECT Recipes.id AS id, title, author, text, Ingredients.name || ',' || recipes_ingredients.amount AS ingre FROM recipes_ingredients
 JOIN Recipes ON recipe_id = Recipes.id
 JOIN Ingredients ON Ingredients.id = ingredient_id
)
 GROUP BY id;`

## Recipe Search Query
`SELECT * FROM RecipeView
WHERE NOT EXISTS
(
	SELECT * FROM recipes_ingredients LEFT JOIN
		(
		SELECT name AS ingredientName, id AS ingredientId FROM Ingredients
		WHERE name IN (<LIST OF INGREDIENTS TO SEARCH>)
		)
	ON ingredientId = recipes_ingredients.ingredient_id
	WHERE ingredientName IS NULL 
	AND RecipeView.id = recipes_ingredients.recipe_id
);`

## Database distribution
We will add the database file to this repo soon.