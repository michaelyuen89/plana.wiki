## **users**
|column name|data type|details|
|-----------|-----------|-----------|
|id|integer|not null, primary key|
|fname|string|not null|	
|lname|string|not null|	
|email|string|not null, index, unique|
|password_digest|string|not null|
|session_token|string|not null, index, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## **projects**
|column name|data type|details|
|-----------|-----------|-----------|
|id|integer|not null, primary key|
|name|string|not null|
|description|body|not null|
|user_id|integer|not null, index, foreign_key|
|team_id|integer|not null, index, foreign_key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## **tasks**
|column name|data type|details|
|-----------|-----------|-----------|
|id|integer|not null, primary key|
|name|string|not null|
|description|body|not null|
|due_date|datetime|not null|
|project_id|integer|not null, index, foreign_key|
|assignee_id|integer|not null, index, foreign_key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## **teams**
|column name|data type|details|
|-----------|-----------|-----------|
|id|integer|not null, primary key|
|name|string|not null|
|description|body|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|






