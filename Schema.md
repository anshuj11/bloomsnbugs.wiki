
### Listings

| Field_name  | Type     | Constraints      |
|-------------|----------|------------------|
| Id          | Integer  | not null, unique |
| Title       | String   | not null         |
| Description | Text     | not null         |
| created_at  | datetime | not null         |
| updated_at  | datetime | not null         |

### Users

| Field_name | Type     | Constraints      |
|------------|----------|------------------|
| Id         | Integer  | not null, unique |
| Name       | String   | not null         |
| Address    | String   | not null         |
| created_at | datetime | not null         |
| updated_at | datetime | not null         |

### Transactions

| Field_name | Type     | Constraints      |
|------------|----------|------------------|
| Id         | Integer  | not null, unique |
| Amount     | float    | not null         |
| User_id    | Integer  | not null         |
| created_at | datetime | not null         |


### Reviews

| Field_name | Type     | Constraints      |
|------------|----------|------------------|
| Id         | Integer  | not null, unique |
| Listing_id | Integer  | not null         |
| User_id    | Integer  | not null         |
| body       | Integer  | not null         |
| created_at | datetime | not null         |
| updated_at | datetime | not null         |
