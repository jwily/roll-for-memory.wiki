[[images/database.png]]

## Users
column name | data type | details
--- | --- | ---
id | integer | primary key
username | string(30) | not null, unique
email | string(255) | not null, unique
hashedPassword | string.binary | not null

## Notebooks
column name | data type | details
--- | --- | ---
id | integer | primary key
name | string(255) | not null
userId | integer | not null, foreign key

## Notes
column name | data type | details
--- | --- | ---
id | integer | primary key
name | string(255) | not null
content | text | not null
userId | integer | not null, foreign key
notebookId | integer | not null, foreign key