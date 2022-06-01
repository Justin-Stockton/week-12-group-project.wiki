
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
userId  | int | not null, foreign key
gameId  | int | not null, foreign key

## `Reviews`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
review  | text | not null
userId  | int | not null, foreign key
gameId  | int | not null, foreign key

## `Games`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
name  | string | not null
tags  | string | not null
gameImage  | string | not null
description  | text | not null

## `Ownership`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
userId  | int | not null, foreign key
gameId  | int | not null, foreign key

## `playedGames`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
userId  | int | not null, foreign key
gameId  | int | not null, foreign key
timePlayed  | int | not null

## `playingGames`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
userId  | int | not null, foreign key
gameId  | int | not null, foreign key
timePlayed  | int | not null

## `wantedGames`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
userId  | int | not null, foreign key
gameId  | int | not null, foreign key
wantScale  | int | not null




