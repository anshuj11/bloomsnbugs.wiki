
### Listings

| Field_name  | Type     | Constraints      |
|-------------|----------|------------------|
| Id          | Integer  | not null, unique |
| Title       | String   | not null         |
| Description | Text     | not null         |
| Price       | Float    | not null, > 0    |
| created_at  | datetime | not null         |
| updated_at  | datetime | not null         |

#### Associations
* has many: likes
* has many: reviews




### Users

| Field_name | Type     | Constraints      |
|------------|----------|------------------|
| Id         | Integer  | not null, unique |
| Email      | String   | not null, unique |
| Name       | String   | not null         |
| Address    | String   | not null         |
| subscribes | Boolean  | default=false    |
| IsOwner    | Boolean  | default=false    |
| password_d | String   | not null         |
| session_tkn| String   | not null         |
| created_at | datetime | not null         |
| updated_at | datetime | not null         |


#### Associations
* has many: transactions
* has many: reviews
* has_many: search tags



### Transactions

| Field_name | Type     | Constraints      |
|------------|----------|------------------|
| Id         | Integer  | not null, unique |
| Amount     | float    | not null         |
| User_id    | Integer  | not null         |
| created_at | datetime | not null         |

#### Associations
* has one: user
* has many: listings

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

### Tags

| Field_name | Type     | Constraints      |
|------------|----------|------------------|
| Id         | Integer  | not null, unique |
| Name       | Integer  | not null         |

### ListingTags

| Field_name | Type     | Constraints      |
|------------|----------|------------------|
| Id         | Integer  | not null, unique |
| Tag_id     | Integer  | not null         |
| Listing_id | Integer  | not null         |


### TransactionListings

| Field_name | Type     | Constraints      |
|------------|----------|------------------|
| Id         | Integer  | not null, unique |
| Txn_id     | Integer  | not null         |
| Listing_id | Integer  | not null         |
