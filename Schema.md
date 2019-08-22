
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

