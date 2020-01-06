# Database Schema

### `user`

| Column name   | Data type     | Details|
| ------------- |:-------------:| -----|
| `id`          | integer       | not null, primary key |
|`username`	|string	        |not null, indexed, unique|
|`email`	|string	        |not null, indexed, unique|
|`first_name`    |string       |not null |
|`last_name`    |string       |not null |
|`password_digest`|string	|not null|
|`session_token`|string	        |not null, indexed, unique|
|`created_at`	|datetime	|not null|
|`updated_at`	|datetime	|not null|


### `course`

| Column name   | Data type     | Details|
| ------------- |:-------------:| -----|
| `id`          | integer       | not null, primary key |
|`title`	|string	        |not null|
|`subtitle`	|string	        |not null|
|`teacher_id`     |integer	|not null, foreign key|
|`price`        |integer        |not null|
|`rating`       |integer	|not null|
|`rating_count` |integer	|not null|
|`student_count`|integer	|not null|
|`languages`    |string  	|not null|
|`learning_goals`|text          |not null|
|`requirements` |text           |not null|
|`description`  |text           |not null|
|`audience`     |text           |not null|
|`created_at`   |datetime       |not null|
|`updated_at`   |datetime       |not null|

### `course_content`

| Column name   | Data type     | Details|
| ------------- |:-------------:| -----|
|`id`           |integer        | not null, unique |
|`course_id`    |integer        | not null, foreign key |
|`index`        |integer        | not null |
|`title`        |string         | not null |
|`created_at`   |datetime       |not null|
|`updated_at`   |datetime       |not null|

### `video`

| Column name   | Data type     | Details|
| ------------- |:-------------:| -----|
|`id`           |integer        | not null, unique |
|`course_content_id`|integer    | not null, foreign key |
|`title`        |string         | not null |
|`url`          |string         | not null |
|`duration`     |integer        | not null |
|`index`        |integer        | not null |
|`created_at`   |datetime       |not null|
|`updated_at`   |datetime       |not null|

### `review`

| Column name   | Data type     | Details|
| ------------- |:-------------:| -----|
|`id`           |integer        | not null, unique |
|`course_id`    |integer        | not null, foreign key |
|`user_id`      |integer        | not null, foreign key |
|`rating`       |integer        | not null |
|`body`         |text           | not null |
|`created_at`   |datetime       |not null|
|`updated_at`   |datetime       |not null|
