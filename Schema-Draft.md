# users

| col      |  data_type | detail                    |
|----------|------------|---------------------------|
| id       | integer    | not null, primary key     | 
| username | string     | not null, indexed, unique | 
| email    | string     | not null, indexed, unique | 
| pw_digest| string     | not null                  | 
| sess_tok | string     | not null, indexed, unique | 
| first_n  | string     | not null                  | 
| second_n | string     | not null                  | 
| created@ | datetime   | not null                  | 
| updated@ | datetime   | not null                  | 

* A User has many photos. A User has many albums. A User has many comments.


# photos

| col      |  data_type | detail                    |
|----------|------------|---------------------------|
| title    | string     | not null                  |
| id       | integer    | not null, primary key     | 
| user_id  | integer    | not null, indexed, f-key  | 
| desc.    | text       |                           | 
| created@ | datetime   | not null                  | 
| updated@ | datetime   | not null                  | 

* A photo belongs to a User. A photo has many comments. A photo has many tags.

# albums

| col      |  data_type | detail                    |
|----------|------------|---------------------------|
| id       | integer    | not null, primary key     | 
| title    | string     | not null                  |
| user_id  | integer    | not null, indexed, f-key  | 
| descript | text       |                           | 
| created@ | datetime   | not null                  | 
| updated@ | datetime   | not null                  | 

* An Album belongs to a User. An Album has many Photos.

# comments

| col      |  data_type | detail                    |
|----------|------------|---------------------------|
| id       | integer    | not null, primary key     | 
| user_id  | integer    | not null, indexed, f-key  | 
| photo_id | integer    | not null, indexed, f-key  | 
| body     | text       | not null                  |
| created@ | datetime   | not null                  | 
| updated@ | datetime   | not null                  | 

* A Comment belongs to a User. A Comment belongs to a Photo.

# joins_photos_albums

| col      |  data_type | detail                    |
|----------|------------|---------------------------|
| album_id | integer    | not null, f-key           | 
| photo_id | integer    | not null, indexed, f-key  | 

## Associations Draft

### class User
   has_many :photos,<br>
     class_name: :Photo,<br>
     foreign_key: :user_id<br>
<br>
   has_many :albums,<br>
     class_name: :Album,<br>
     foreign_key: :user_id<br>
<br>
   has_many :comments,<br>
     class_name: :User,<br>
     foreign_key: :user_id<br>
end<br>
<br>
### class Photo

   belongs_to :user,<br>
     class_name: :User,<br>
     foreign_key: :user_id<br>
<br>
   belongs_to :album,<br>
     class_name: :Album,<br>
     foreign_key: :album_id<br>
<br>
   has_many :comments,<br>
     class_name: :Comment,<br>
     foreign_key: :photo_id<br>
<br>
end<br>

### class Album
   belongs_to :user,<br>
     class_name: :User,<br>
     foreign_key: :user_id<br>
<br>
   has_many :photos,<br>
     class_name: :Photo,<br>
     foreign_key: :album_id<br>
end<br>

### class Comment
   belongs_to :user,<br>
     class_name: :User,<br>
     foreign_key: :user_id<br>
<br>
   belongs_to :photo,<br>
     class_name: :Photo,<br>
     foreign_key: :photo_id<br>
end<br>
