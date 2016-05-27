### Users

***

+ **Get all users informations**<p>
  - Format<p>
  `GET /users`<p>
  `PS: headers section has to include 'Authorization=JWT <token number>'`<p>
  - Request Example<p>
  `GET 192.168.5.132/users`<p>
  - Response Example<p>
  ```
  [
    {
      "username": "admin",
      "uuid": "c31a2e99-987d-4f65-9559-22e22ff603da",
      "avatar": "defaultAvatar.jpg",
      "isAdmin": true,
      "isFirstUser": true,
      "type": "user"
    },
    {
      "username": "hello",
      "uuid": "60bdf23a-479f-4753-a15a-d9942513ce3b",
      "avatar": "defaultAvatar.jpg",
      "email": "qq@qq.com",
      "isAdmin": true,
      "isFirstUser": false,
      "type": "user"
    }
  ]
  ```

+ **Add a new user**<p>
  - Format<p>
  `POST /users`<p>
  `PS:`<p>
  `a. headers section has to include 'Authorization=JWT <token number>'`<p>
  `b. body section has to include five fields just like: 'username=<new_username>' & 'password=<new_password>' &  'email=<new_email>'  &  'isAdmin=<true/false>' & isFirstUser=<true/false>`<p>
  - Request Example<p>
  `POST 192.168.5.132/users`<p>
  - Response Example<p>
  ```
  {
    "__v": 0,
    "uuid": "60bdf23a-479f-4753-a15a-d9942513ce3b",
    "username": "hello",
    "password": "$2a$10$DMVwCda6YkAgrvZHmoKnr.GZ2jZD12qZvZsIy.gWZSMjJ5Btxzwlm",
    "avatar": "defaultAvatar.jpg",
    "isAdmin": true,
    "email": "qq@qq.com",
    "isFirstUser": false,
    "type": "user",
    "_id": "5747ba7ca1626e8c344c3e0c"
  } 
  ```

+ **delete a user**<p>
  - Format<p>
  `DELETE /users`<p>
  `PS:`<p>
  `a. headers section has to include 'Authorization=JWT <token number>'`<p>
  `b. body section has to include a field named 'uuid' which pointed to the user whom will be deleted, just like: 'uuid=<user_uuid>'`<p>
  - Request Example<p>
  `DELETE 192.168.5.132/users`<p>

+ **Rename one user**<p>
  - Format<p>
  `PATCH /users`<p>
  `PS:`<p>
  `a. headers section has to include 'Authorization=JWT <token number>'`<p>
  `b. body section has to include two fields just like: 'uuid=<user_uuid>' & 'username=<new_user_name>'`<p>
  - Request Example<p>
  `PATCH 192.168.5.132/users`<p>