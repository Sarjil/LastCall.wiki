**Users**
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|username   | string  | not null, indexed, unique|
|email      | string  | not null, indexed, unique|
|password_digest| string| not null|
|session_token|string|not null, unique|
|created_at|datetime|not null|
|updated_at|datetime| not null|

**Beers**
|column name|data type|details|
|-----------|---------|-------|
|id| integer| not null, primary key|
|name | string | not null, indexed, unique|
| brewery_id | integer | not null, indexed, foreign key|
|type|string|not null|
|created_at| datetime| not null|
|updated_at| datetime| not null| 


**Breweries**
|column name|data type|details|
|-----------|---------|-------|
|id| integer| not null, primary key|
|name| string | not null, indexed, unique| 
|location|string|not null|
|created_at|datetime| not null|
|updated_at|datetime| not null



**Comments**
|column name|data type|details|
|-----------|---------|-------|
|id| integer| not null, primary key|
|author_id| integer| not null, indexed, foreign key|
|body|text|not null|
|created_at|datetime| not null|
|updated_at|datetime| not null| 


**Check-Ins**
|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|author_id| integer| not null, indexed, foreign key|
|beer_id|integer| not null, indexed, foreign key|
|body|text|not null| 
|created_at| datetime| not null|
|updated_at| datetime| not null| 
