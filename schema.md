Users
-------
|Column Name | Data Type| Details |
| ---------- | -------- | ------- |
|id          | integer  | not null, primary key|
|email       | string   | not null, indexed, uniqued|
|username    | string   | not null, uniqued, indexed|
|password    | string   | not null|
|password_digest|string | not null, indexed, unique|
|admin | boolean | default: false|
|picture | string | allow null
|created_at  | datetime | not null |
| updated_at | datetime | not null |
-----
index on username, unique: true |
index on email, unique: true |
index on session_token, unique: true |


Businesses
------------
|Column Name | Data Type| Details |
| ---------- | -------- | ------- |
|name        | string   | not null, indexed|
|Address    | string   | not null|
| city  | string | not null
| state | string | not null
|Phone number| string   | not null
|Website     | string   | not null
|zipcode | integer | not null
|latitude | float | not null
|longitude | float | not null
|category1 | integer | not null, indexed
|category2 | integer | allow null, indexed
|category3 | integer | allow null, indexed
----------
index on name, not null, index is unique |
index on three different categories |


Reviews
------------------------------------
|Column Name | Data Type| Details |
| ---------- | -------- | ------- |
|content     | text     | not null|
|user_id     | integer  | not null, indexed
|business_id | integer  | not null, indexed
|created_at  | datetime | not null, indexed
|updated_at  | datetime | not null
|picture     | string . | allow null
-------------------------------------- 
index on user_id |
index on business_id |
index on user_id, created_at |
index on business_id, created_at |

Categories
--------------------
|column name| data type| details|
|-----------|----------| --------
|name       | string   | not null, indexed|
|            |         | .  
---------------------------------------    
index on name, unique true, |
