
![Screenshot_8](https://user-images.githubusercontent.com/99220434/171510385-88aceaac-b323-4667-92fc-3effa340b8c7.png)


## `Users`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
username  | string | not null, unique
email  | string | not null, indexed, unique

## `Password`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
Password  | string | not null
userId  | int | not null, foreign key


## `Comments`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
comment  | text | not null
userId  | int | not null
gameId  | int | not null


