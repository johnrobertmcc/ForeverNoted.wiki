## Users

|Column | Data   |  Details |
|---|---|---|
|  id |  integer | not null, unique  |
|  username |  string |  unique, indexed, not null |
|  password_digest | string  | not null  |  
|  session_token |  string | not null, indexed  |  

## Notes
|Column | Data   |  Details |
|---|---|---|
|  tag |  boolean |  unique |
| id  |  integer |  primary key |
| tag_id  | integer  | not null |
| body  | string  | not null |
| title  | string  | not null |
| Date  | integer/date  | not null |

> belongs_to notebook, has_many tags



## Notebooks
|Column | Data   |  Details |
|---|---|---|
| id  |  integer | not null  |
|  note_id | integer  | null allowed |

> has_many notes

## Tags
|Column | Data   |  Details |
|---|---|---|
| color  | string  | null allowed  |
| id  | integer  | not null |


> belongs_to notes