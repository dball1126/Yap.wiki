Users
-------
|Column Name | Data Type| Details |
| ---------- | -------- | ------- |
|id          | integer  | not null, primary key|
|email       | string   | not null, indexed, uniqued|
|username    | string   | not null, uniqued, indexed|
|password    | string   | not null|
|password_digest|string | not null, indexed, unique|
|created_at  | datetime | not null |
| updated_at | datetime | not null |
-----
index on username, unique: true
index on emai, unique: true
index on session_token, unique: true

Businesses
------------
|Column Name | Data Type| Details |
| ---------- | -------- | ------- |
|name        | string   | not null|
|Address    | string   | not null|
| city  | string | not null
| state | string | not null
|Phone number| string   | not null
|Website     | string   | not null
zipcode | integer | not null
latitude | float | not null
longitude | float | not null

----------
|Column Name | Data Type| Details |
| ---------- | -------- | ------- |
|
