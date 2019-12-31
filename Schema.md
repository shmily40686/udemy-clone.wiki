# Database Schema

### `users`

| Column name   | Data type     | Details|
| ------------- |:-------------:| -----:|
| `id`          | integer       | not null, primary key |
|`username`	|string	        |not null, indexed, unique|
|`email`	|string	        |not null, indexed, unique|
|`password_digest`|string	|not null|
|`session_token`|string	        |not null, indexed, unique|
|`created_at`	|datetime	|not null|
|`updated_at`	|datetime	|not null|


### `course`

| Column name   | Data type     | Details|
| ------------- |:-------------:| -----:|
| `id`          | integer       | not null, primary key |
|`title`	|string	        |not null|
|`subtitle`	|string	        |not null|
|`teacher_id`     |integer	|not null, foreign key|
|`rating`       |integer	|not null|
|`rating_count` |integer	|not null|
|`student_count`|integer	|not null|
|`languages`    |string	|not null|







