# Postgres Database Schema

## `users`

| Column Name | Data Type | Details |
| ----------- | :-------: | ------- |
| `id` | bigint | not null, primary key |
| `email` | string | not null, indexed, unique |
| `phone_number` | string | not null, indexed, unique |
| `display_name` | string |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `password_digest` | string |
| `session_token` | string | not null, indexed, unique |
| `is_owner` | boolean | not null |
| `neighborhood_id` | integer | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `neighborhood_id` references `neighborhoods`
- index on `email, unique: true`
- index on `phone_number, unique: true`
- index on `session_token, unique: true`
- index on `neighborhood_id`
- `has_one primary_neighborhood`
- `has_many reservations`
- `has_many restaurants_owned`
- `has_many restaurants_visited, through: reservations`
- `has_many reviews, through: reservations`

## `restaurants`

| Column Name | Data Type | Details |
| ----------- | :-------: | ------- |
| `id` | bigint | not null, primary key |
| `url_id` | string | not null, indexed, unique |
| `name` | string | not null, indexed |
| `bio` | string | not null |
| `address` | string | not null |
| `phone_number` | string | not null |
| `price_range` | integer | not null, indexed |
| `neighborhood_id` | string | not null, indexed, foreign key |
| `cuisine_id` | string | not null, foreign key |
| `owner_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `neighborhood_id` references `neighborhoods`
- `cuisine_id` references `cuisines`
- `owner_id` references `users`
- index on `url_id, unique: true`
- index on `name`
- index on `neighborhood`
- index on `cuisine`
- index on `price_range`
- index on `owner_id`
- `belongs_to owner`
- `has_many reservations`
- `has_many reviews, through: reservations`

## `reservations`

| Column Name | Data Type | Details |
| ----------- | :-------: | ------- |
| `id` | bigint | not null, primary key |
| `date` | date | not null |
| `time` | time | not null |
| `spaces_reserved` | integer | not null |
| `diner_id` | integer | not null, indexed, foreign key |
| `restaurant_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `diner_id` references `users`
- `restaurant_id` references `restaurants`
- index on `[user_id, restaurant_id], unique: true`
- `belongs_to diner`
- `belongs_to restaurant`
- `belongs_to review`

## `reviews`

| Column Name | Data Type | Details |
| ----------- | :-------: | ------- |
| `id` | bigint | not null, primary key |
| `overall` | integer | not null |
| `food` | integer | not null |
| `service` | integer | not null |
| `ambience` | integer | not null |
| `review` | text |
| `reservation_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `reservation_id ` references `reservations`
- index on `reservation_id, unique: true`
- `has_one diner, through: reservations`
- `has_one restaurant, through: reservations`
- `has_one reservation`

## `available_times`

| Column Name | Data Type | Details |
| ----------- | :-------: | ------- |
| `id` | bigint | not null, primary key |
| `date` | date | not null, indexed |
| `time` | time | not null, indexed |
| `limit` | integer | not null |
| `restaurant_id` | integer | not null, indexed, foreign_key |

- index on `[date, time, restaurant_id], unique: true`

## `neighborhoods`

| Column Name | Data Type | Details |
| ----------- | :-------: | ------- |
| `id` | bigint | not null, primary key |
| `name` | string | not null |

## `cuisines`

| Column Name | Data Type | Details |
| ----------- | :-------: | ------- |
| `id` | bigint | not null, primary key |
| `name` | string | not null |