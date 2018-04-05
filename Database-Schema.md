# Database Schema
## `users`

| column name   | data type     | details  |
| ------------- |:-------------:| -----:|
| `id`           | integer | not null, primary key |
| `username`      | string      |   not null, indexed, unique |
| `email`         | string      |    not null, unique |
| `icon_img_url`  | string | not null |
|`password_digest` |	string	 | not null |
|`session_token`   |	string	 |not null, indexed, unique|
|`created_at`      |datetime   |  not null |
|`updated_at`	 | datetime   |not null |

* index on `username, unique: true`
* index on `session_token, unique: true`
* `user` `has_many :routes`
* `user` `has_many :workouts`

## `routes`
| column name   | data type     | details  |
| ------------- |:-------------:| -----:|
|`id`           |  integer	| not null, primary key |
|`user_id`      |	integer |	not null, indexed, foreign key|
|`title`        | string        | not null|
|`description`  | string        | not null|
|`start_lat`     |	float   |	not null |
|`start_lng`     |	float   |	not null |
|`end_lat`     |	float   |	not null |
|`end_lng`     |	float   |	not null |
|`distance`     |	float   |	not null |
|`distance_unit`     |	string   |	not null, default: "miles |
|`duration`     |	string |	not null|
|`elevation_gain` |	string| 	not null|
|`elevation_unit` |	string| 	not null|
|`private` |	boolean| 	not null, default: false|
|`mapped_route`| text | default: [], array: true|
|`created_at` |	datetime |	not null|
|`updated_at`|	datetime |	not null|
* `user_id` references `user`
* index on `user_id`
* `route` `belongs_to :user`
* `route` `has_many :workouts`
* index on `[user_id, title]` `unique: true


## `workouts`
| column name   | data type     | details  |
| ------------- |:-------------:| -----:|
|`id` |	integer	| not null, primary key |
|`user_id` |	integer |	not null, indexed, foreign key|
|`title` | string| not null|
|`route_id`| integer | not null, indexed, foreign key |
|`activity_type` |	string |	not null|
|`time` |	integer |	not null|
|`created_at` |	datetime |	not null|
|`updated_at`|	datetime |	not null|

* `user_id` references `user`
* `workout` `belongs_to :user`
* `workout` `belongs_to :route`
* `workout` `has_one :distance through: :route`
* `workout` `has_one :elevation through: :route`
* index on `[user_id, title]` `unique: true




