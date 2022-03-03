# Schema
![](https://user-images.githubusercontent.com/91238232/156654609-77fe7995-fb3b-42ed-ac55-0db30ecad135.png)

# Tables

## users
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key |
| email | string | not null, min_length: 3, indexed, unique |
| username | string | not null, min_length: 4, max_length: 20, indexed, unique |
| hashed_password | string | not null|
| created_at | datetime | not null |
| updated_at | datetime | not null |

- Index on `email, unique: true`
- Index on `username, unique: true`

## images
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| image | string | not null |
| summary | string | not null |
| user_id | integer | not null, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |

- `user_id` references `users` Table

## comments 
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| content | string | not null |
| user_id | integer | not null, foreign key  |
| image_id | integer | not null, foreign key  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

- `user_id` references `users` Table
- `image_id` references `images` Table

## likes
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| image_id | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

- `user_id` references `users` Table
- `image_id` references `images` Table

## follows
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key |
| target_id | integer | not null, foreign key |
| user_id | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

- `target_id` references `users` Table
- `user_id` references `users` Table