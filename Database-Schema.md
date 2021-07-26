

## **Users**
| column name| data type|details|
|------------|----------|--------|
| id| integer | not null, primary key|
|username| string | not null, unique|
|hashedPassword| string | not null| 
|email | string | not null, unique|
| created_at|datetime|not null|
|updated_at	|datetime|not null|



## **Questions**
| column name| data type|details|
|------------|----------|--------|
|id| integer| not null, primary key|
|question| string | not null|
|additional_info|string ||
|userId| integer| not null, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

> **userId** references **users**

## **Answers**
| column name| data type|details|
|------------|----------|--------|
|id|integer|not null, primary key|
|answer| string | not null|
|questionId| integer | not null, foreign key|
|userId| integer| not null, foreign key|
|created_at| datatime| not null|
|updated_at| datatime| not null|

> **questionId** references **questions** table

> **userId** references **users** table

## **Upvotes**
| column name| data type|details|
|------------|----------|--------|
|id| integer| not null, primary key|
|userId| integer| not null, foreign key|
|questionId| integer| foreign key|
|answerId| integer| foreign key|

> **userId** references **users** table

> **questionId** references **questions** table

> **answerId** refences **answers** table


## **Downvotes**
| column name| data type|details|
|------------|----------|--------|
|id| integer| not null, primary key|
|userId| integer| not null, foreign key|
|questionId| integer| foreign key|
|answerId| integer| foreign key|

> **userId** references **users** table

> **questionId** references **questions** table

> **answerId** refences **answers** table





