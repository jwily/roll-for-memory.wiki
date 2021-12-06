## Users
column name | data type | details
--- | --- | ---
id | integer | primary key
username | string(30) | not null, unique
email | string(256) | not null, unique
hashedPassword | string.binary | not null

## Notes
column name | data type | details
--- | --- | ---
id | integer | primary key
name | string(256) |
content | text |
userId | integer | not null, foreign key
notebookId | integer | not null, foreign key

## Notebooks
column name | data type | details
--- | --- | ---
id | integer | primary key
name | string(256) | not null
userId | integer | not null, foreign key