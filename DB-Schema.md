First, please accept my apology that I couldn't get tables to drag-and-drop on my touchpad for the diagrams. Code is provided below each schema so that you can replicate them as needed.

# Self-referential

I want to see if I can make this work, where the comments table is able to optionally reference itself for comment threading.
![image](https://user-images.githubusercontent.com/93889655/172463023-63e98e28-8c08-4654-b3b3-88fde3e86158.png)

## Code for self-referential db
For use at https://dbdiagram.io/d
```
Table users as U {
  id int [pk, increment] // auto-increment
  username varchar
  email varchar
  hashed_password varchar
  created_at timestamp
}

Table posts as P {
  id int [pk, increment]
  userId int [ref: > U.id]
  title varchar
  body text
  created_at timestamp
  updated_at timestamp
}

Table comments as C {
  id int [pk, increment]
  userId int [ref: > U.id]
  postId int [ref: > P.id]
  parentId int [ref: > C.id]
  body text
  created_at timestamp
  updated_at timestamp
}

Table votes as V {
  id int [pk, increment]
  userId int [ref: > U.id]
  postId int [ref: > P.id]
  commentId int [ref: > C.id]
  value int
  created_at timestamp
  updated_at timestamp
}
```

# Join table
If I can't do the table self-referentially, then I'll use a join table to point comments to their parent post or comment.
![image](https://user-images.githubusercontent.com/93889655/172464454-eccc35db-0708-4cec-8c3b-6ca272d9f0de.png)

## Code for join-table db
For use at https://dbdiagram.io/d
```
Table users as U {
  id int [pk, increment] // auto-increment
  username varchar
  email varchar
  hashed_password varchar
  created_at timestamp
}

Table posts as P {
  id int [pk, increment]
  userId int [ref: > U.id]
  title varchar
  body text
  created_at timestamp
  updated_at timestamp
}

Table comments as C {
  id int [pk, increment]
  userId int [ref: > U.id]
  body text
  created_at timestamp
  updated_at timestamp
}

Table parents as Pa {
  commentId int [pk, ref: > C.id]
  parentId int [ref: > C.id, ref: > P.id]
}
```