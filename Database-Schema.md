# Schema
![](https://user-images.githubusercontent.com/69406415/156451368-483447c9-49b5-4663-8b7d-51c7a1bd136c.png)

# Tables

## users
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key |
| email | string | not null, min_length: 3, indexed, unique |
| username | string | not null, min_length: 4, max_length: 20, indexed, unique |
| hashed_password | string | not null|
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- Index on `email, unique: true`
- Index on `username, unique: true`

## images
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| image | string | not null |
| summary | string | not null |
| user_id | int | not null, foreign key|
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- `user_id` references `users` Table

## comments 
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| content | string | not null |
| user_id | int | not null, foreign key  |
| image_id | int | not null, foreign key  |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- `user_id` references `users` Table
- `image_id` references `images` Table

## likes
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key |
| user_id | int | not null, foreign key |
| image_id | int | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- `user_id` references `users` Table
- `image_id` references `images` Table

## likes
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key |
| user_id | int | not null, foreign key |
| image_id | int | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- `user_id` references `users` Table
- `image_id` references `images` Table

## Following Feed
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key |
| host_id | int | not null, foreign key |
| follower_id | int | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

- `host_id` references `users` Table
- `follower_id` references `users` Table