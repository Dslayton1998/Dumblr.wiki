# **Database Schema**

## `Users`

| Column Name     	| Data Type 	| Details                   	|
|-----------------	|-----------	|---------------------------	|
| id              	| integer   	| not null, primary key     	|
| username        	| string    	| not null                  	|
| email           	| string    	| not null, indexed, unique 	|
| hashed_password 	| string    	| not null                  	|

## `Blogs`

| Column Name 	   | Data Type 	  | Details               	|
|-------------	   |-----------	  |-----------------------	|
| id          	   | integer   	  | not null, primary key 	|
| title       	   | string    	  | not null              	|
| blog_name        | string       | not null                    |
| description      | string       | not null                    |
| owner_id   	   | integer   	  | not null, foreign key       |
| profile_image    | string    	  | optional              	|
| background_image | string    	  | optional              	|
| primary_blog     | boolean      | not null              	|
| public           | boolean      | not null              	|

* `owner_id` references `Users` table

## `Posts`

| Column Name  	| Data Type 	| Details               	|
|--------------	|-----------	|-----------------------	|
| id           	| integer   	| not null, primary key 	|
| user_id       | integer   	| not null, foreign key 	|
| blog_id       | integer   	| not null, foreign key 	|
| image         | string   	| optional 	                |
| caption       | string   	| not null, primary key 	|


* `user_id` references `Users` table
* `blog_id` references `Blogs` table


## `Likes`

| Column Name 	| Data Type 	| Details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| post_id     	| integer   	| not null, foreign key         |
| user_id     	| integer   	| not null, foreign key         |

* `post_id` references `Posts` table
* `user_id` references `Users` table

## `Comments`

| Column Name 	| Data Type 	| Details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| comment       | string    	| not null              	|
| user_id    	| integer   	| not null, foreign key         |
| post_id   	| integer       | not null, foreign key         |

* `user_id` references `Users` table

# Visual:
![Screenshot (14)](https://github.com/Dslayton1998/Dumblr/assets/132595544/9cdaf140-999a-4c44-a77a-cda3e36ce611)
