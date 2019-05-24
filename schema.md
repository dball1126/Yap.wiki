Users
-------
|Column Name | Data Type| Details |
| ---------- | -------- | ------- |
|id          | integer  | not null, primary key|
|email       | string   | not null, indexed, uniqued|
|username    | string   | not null, uniqued, indexed|
|password_digest|string | not null, indexed, unique|
|picture | string | allow null
|created_at  | datetime | not null |
| updated_at | datetime | not null |
-----
index on username, unique: true 

index on email, unique: true 

index on session_token, unique: true 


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
------------------------
index on name, not null, index is unique

index on [latitude, longitude] grouped together

index on three different categories

Categories
------------------------------------
|Column Name | Data Type| Details |
| ---------- | -------- | ------- |
|name        | string   | not null, indexed|
|business_id | integer  | allow null, indexed
|created_at  | datetime | not null
|updated_at  | datetime | not null
-------------------------------------- 
index on category name

index on business_id


Reviews
------------------------------------
|Column Name | Data Type| Details |
| ---------- | -------- | ------- |
|content     | text     | not null|
|author_id     | integer  | not null, indexed
|business_id | integer  | not null, indexed
|created_at  | datetime | not null, indexed
|updated_at  | datetime | not null
|picture     | string   | allow null
|rating.     | integer  | not null, indexed
-------------------------------------- 
index on author_id 

index on business_id 

index on user_id, created_at 

index on rating
<<<<<<< HEAD

Business Categories
--------------------
|column name| data type| details|
|-----------|----------| --------
|id           | integer   | not null, indexed, primary key|
|category_id   | integer   | not null, foreign key, indexed|
|business_id  | integer   | not null, foreign key, indexed|
|created_at  | datetime   | not null|
|updated_at   | datetime   | not null|
---------------------------------------    

	category_id references categories table
	business_id references business table
	indexed category_id and business_id; the pair are unique
	belongs to a business
	belongs to a category
=======

>>>>>>> 957aa2196cd48eb088758e1d081eb5e6ef010ee1
