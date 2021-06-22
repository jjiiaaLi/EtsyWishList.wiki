Welcome to the EtsyWishList wiki!

# **Database Schema**

## 'users'
| Column Name  | data type  | details.    |
|--------------|------------|-------------|
| id           | integer    | not null, pk|
| name         | string.    | not null, unique   |
| email        | string     | not null, unique   |
| hashed password| string. | not null, unique|
| friends | string. | |
|created at|datetime|not null|
|updated at|datetime|not null|



## 'Wish Lists'
| Column Name  | data type  | details.    |
|--------------|------------|-------------|
| id           | integer    | not null, pk|
| user_id| integer| not null|
| name | string | not null |
| bought |string|  |

* user_id references users, wish lists have one user, users have many wish lists
* products refers to a list product_ids, not sure how that would work with api

## 'Products'

| Column Name  | data type  | details.    |
|--------------|------------|-------------|
| id           | integer    | not null, pk|
| product_id.  |integer.    |not null    |
| wishlist_id | integer |  fk |
| name | string | not null |
| image_url | string | not null |
| price | string | not null |

