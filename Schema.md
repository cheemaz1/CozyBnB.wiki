# Postgres Database Schema 

## `users`
| Column name       | data type  | details                   |
|-------------------|------------|---------------------------|
| 'id'              | integer    | not null, primary key     |
| 'email'           | string     | not null, indexed, unique |
| 'username'        | string     | not null, indexed, unique |
| 'first_name'      | string     | not null                  |
| 'last_name'       | string     | not null                  |
| 'birthday'        | date       | not null                  |
| 'password_digest' | string     | not null                  |
| 'session_token'   | string     | not null, indexed, unique |
| 'created_at'      | datetime   | not null                  |
| 'updated_at'      | datetime   | not null                  |

+ index on username, unique: true 
+ index on email, unique: true
+ index on session_token, unique: true 


## `houses`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| 'id'         | integer   | not null, primary key          |
| 'house_name' | string    | not null, indexed, unique      |
| 'location'   | string    | not null, indexed              |
| 'owner_id'   | string    | not null, indexed, foreign_key |
| 'created_at' | datetime  | not null                       |
| 'updated_at' | datetime  | not null                       |

+ index on owner_id
+ owner_id references users table

# `bookings`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| 'id'         | integer   | not null, primary key          |
| 'house_id'   | integer   | not null, indexed, foreign key |
| 'user_id'    | string    | not null, indexed, foreign key |
| 'check_in'   | date      | not null                       |
| 'edit'       | date      |                                |
| cancel'      | boolean   |                                |
| 'created_at' | datetime  | not null                       |
| 'updated_at' | datetime  | not null                       |

# `reviews`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| 'id'         | integer   | not null, primary key          |
| 'author_id'  | string    | not null, indexed, foreign key |
| 'body'       | string    | not null                       |
| 'created_at' | datetime  | not null                       |
| 'updated_at' | datetime  | not null                       |

