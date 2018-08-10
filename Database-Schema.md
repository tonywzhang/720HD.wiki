**General Schema for "720PICS"**

**`Users Table`**

| **col_Name**          | **data_Type**      |       **details**                  | 
| -------------     |:-------------: | --------------------:          |
| `id`              | integer        | not null, primary key          |
| `username`            | string         | not null, unique                       |
| `email`           | string         | not null, unique       |
| `password_digest` | string         | not null               |
| `session_token`   | string         | not null, indexed, unique      | 
| `location`        | string         | optional text         |
| `created_at`      | datetime       | not null              |
| `updated_at`      | datetime       | not null              |


**`Photos Table`**

| **col_Name**         |  **data_Type**      |       **details**        | 
| -------------   |:-------------: | ------------------:  |
| `id`            | integer        | not null, primary key|
| `author_id`     | integer        | not null,indexed, foreign key|
| `title`         | string         | not null, defaults to 'Untitled'     |
| `description`   | text           | optional text        |
| `location`      | string         | optional text        |
| `created_at`    | datetime       | not null             |
| `updated_at`    | datetime       | not null             |

**`Likes Join Table`**

| **col_Name**       | **data_Type**      |       **details**         | 
| -------------  |:-------------: | --------------------: |
| `id`           | integer        | not null, primary key |
| `user_id`      | integer        | not null, indexed, foreign key|
| `photo_id`     | integer        | not null, indexed, foreign key|
| `created_at`   | dateTime       | not null              |
| `updated_at`   | dateTime       | not null              |

**`Follows Join Table`**

| **col_Name**       | **data_Type**      |       **details**         | 
| -------------  |:-------------: | --------------------: |
| `id`           | integer        | not null, primary key |
| `user_id`      | integer        | not null, indexed, foreign key|
| `created_at`   | dateTime       | not null              |
| `updated_at`   | dateTime       | not null              |


**OPTIONAL**

**Galleries Table**

| col_Name         |  data_Type      |       details        | 
| -------------   |:-------------: | ------------------:  |
| `id`            | integer        | not null, primary key|
| `author_id`     | integer      | not null,indexed, foreign key|
| `title`         | string         | gallery name         |
| `description`   | text           | optional text        |
| `location`      | string         | optional text        |
| `created_at`    | datetime       | not null             |
| `updated_at`    | datetime       | not null             |
