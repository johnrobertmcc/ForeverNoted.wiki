## Users

|Column | Data   |  Details |
|---|---|---|
|  id |  integer | not null, unique  |
|  username |  string |  unique, indexed, not null |
|  email |  string |  unique, indexed, not null |
|  password_digest | string  | not null  |  
|  session_token |  string | not null, indexed  |  
| note_id |  integer | not null, indexed  |  
| notebook_id |  integer | not null, indexed  |  
| created_at |  integer | not null |  
| updated_at |  integer | not null |  


## Notes
|Column | Data   |  Details |
|---|---|---|
| id  |  integer |  primary key |
| notebook_id  | integer  | not null |
| body  | string  | not null |
| title  | string  | not null |
| date  | integer/date  | not null |
| created_at |  integer | not null |  
| updated_at |  integer | not null |  
> belongs_to notebook, belongs_to user, has_one tag



## Notebooks
|Column | Data   |  Details |
|---|---|---|
| id  |  integer | not null  |
| user_id  |  integer | not null  |
|  title | string  | null allowed |
| created_at |  integer | not null |  
| updated_at |  integer | not null |  
> has_many notes, belongs_to user

## Tags
|Column | Data   |  Details |
|---|---|---|
| created_at |  integer | not null |  
| updated_at |  integer | not null |  
| id  | integer  | not null |
| user_id  |  integer | not null  |
| name  |  string | not null  |
> belongs_to notes

## note_tags
|Column | Data   |  Details |
|---|---|---|
| note_id  |  integer |  primary key |
| tag_id  | integer  | not null |
| id  | integer  | not null |

