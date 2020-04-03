## **users**
|column name|data type|details|
|-----------|-----------|-----------|
|id|integer|not null, primary key|
|name|string|not null|	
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
|description|body|(optional)|
|user_id|integer|not null, index, foreign_key|
|team_id|integer|not null, index, foreign_key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## **tasks**
|column name|data type|details|
|-----------|-----------|-----------|
|id|integer|not null, primary key|
|name|string|not null|
|description|body| (optional)|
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
|description|body|(optional)|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## **team memberships**
|column name|data type|details|
|-----------|-----------|-----------|
|id|integer|not null, primary key|
|user_id|integer|not null, index, foreign_key|
|team_id|integer|not null, index, foreign_key|
|created_at|datetime|not null|
|updated_at|datetime|not null|



