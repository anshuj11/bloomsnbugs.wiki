
### Listings

| Field_name  | Type     | Constraints      |
|-------------|----------|------------------|
| Id          | Integer  | not null, unique |
| Title       | String   | not null         |
| Description | Text     | not null         |
| created_at  | datetime | not null         |
| updated_at  | datetime | not null         |

#### Associations
* has many: likes
* has many: reviews



### Users

| Field_name | Type     | Constraints      |
|------------|----------|------------------|
| Id         | Integer  | not null, unique |
| Name       | String   | not null         |
| Address    | String   | not null         |
| created_at | datetime | not null         |
| updated_at | datetime | not null         |

#### Associations
* has many: transactions
* has many: reviews



### Transactions

| Field_name | Type     | Constraints      |
|------------|----------|------------------|
| Id         | Integer  | not null, unique |
| Amount     | float    | not null         |
| User_id    | Integer  | not null         |
| created_at | datetime | not null         |

#### Associations
* has one: user

### Reviews

| Field_name | Type     | Constraints      |
|------------|----------|------------------|
| Id         | Integer  | not null, unique |
| Listing_id | Integer  | not null         |
| User_id    | Integer  | not null         |
| body       | Integer  | not null         |
| created_at | datetime | not null         |
| updated_at | datetime | not null         |

#### Associations
* has one: user
* has_one: listing
