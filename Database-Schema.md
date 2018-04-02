# Database Schema
## `users`

| column name   | data type     | details  |
| ------------- |:-------------:| -----:|
| `id`           | integer | not null, primary key |
| `username`      | string      |   not null, indexed, unique |
| `email`         | string      |    not null, unique |
| `icon_img_url`  | string | |
|`password_digest` |	string	 | not null |
|`session_token`   |	string	 |not null, indexed, unique|
|`created_at`      |datetime   |  not null |
|`updated_at`	 | datetime   |not null

## `routes`
| column name   | data type     | details  |
| ------------- |:-------------:| -----:|
|`id` |	integer	| not null, primary key |
|`user_id` |	integer |	not null, indexed, foreign key|
|`title` | string| not null|
|`description`| string| not null|
|`distance` |	integer |	not null |
|`duration` |	integer |	not null|
|`elevation` |	integer| 	not null|
|`date` |	datetime |	not null|
|`activity_type` |	string |	not null|
|`created_at` |	datetime |	not null|
|`updated_at`|	datetime |	not null|

## `workouts`

