### Media Share

***

+ **Get all media share informations**<p>
  - Format<p>
  `GET /mediashare`<p>
  `PS: headers section has to include 'Authorization=JWT <token number>'`<p>
  - Request Example<p>
  `GET 192.168.5.132/mediashare`<p>
  - Response Example<p>
  ```
  [
    {
      "uuid": "7f099a82-471e-4147-a75f-ba39031f6430",
      "latest": [
        {
          "_id": "5746a340aa66826576189d36",
          "docversion": "1.0",
          "creator": "c31a2e99-987d-4f65-9559-22e22ff603da",
          "album": false,
          "sticky": false,
          "archived": false,
          "mtime": 1464247104413,
          "contents": [
            {
              "type": "media",
              "digest": "wowowo",
              "ctime": 1464247104413,
              "creator": "c31a2e99-987d-4f65-9559-22e22ff603da"
            },
            {
              "type": "media",
              "digest": "wiwiwi",
              "ctime": 1464247104413,
              "creator": "c31a2e99-987d-4f65-9559-22e22ff603da"
            }
          ],
          "tags": [],
          "viewers": [
            "aaaaa",
            "bbbbb"
          ],
          "maintainers": [
            "hahaha"
          ]
        }
      ]
    },
  ...
  ```

+ **Create a new media share**<p>
  - Format<p>
  `POST /mediashare`<p>
  `PS:`<p>
  `a. headers section has to include 'Authorization=JWT <token number>'`<p>
  `b. body section has to include four fields just like: 'maintainers=<user1_uuid,user2_uuid,...>' & 'viewers=<user1_uuid,user2_uuid,...>' & 'contents=[{"type":<type>,"digest":<digest>},...]' & 'album=<true/false>' (<user_uuid> in 'maintainers' field is a uuid set in which people can see & delete this share; <user_uuid> in 'viewers' field is a uuid set in which people only can see this share; <type> in 'contents' field is a string which pointed this share's type, just like 'media'; <digest> in 'contents' field is the file's digest number, you can get it from 'media api')`<p>
  - Request Example<p>
  `POST 192.168.5.132/mediashare`<p>
  - Response Example<p>
  ```
  {
    "uuid": "7f099a82-471e-4147-a75f-ba39031f6430",
    "latest": {
      "docversion": "1.0",
      "creator": "c31a2e99-987d-4f65-9559-22e22ff603da",
      "maintainers": [
        "hahaha"
      ],
      "viewers": [
        "aaaaa",
        "bbbbb"
      ],
      "album": "false",
      "sticky": false,
      "archived": false,
      "tags": [],
      "contents": [
        {
          "type": "media",
          "digest": "wowowo",
          "ctime": 1464247104413,
          "creator": "c31a2e99-987d-4f65-9559-22e22ff603da"
        },
        {
          "type": "media",
          "digest": "wiwiwi",
          "ctime": 1464247104413,
          "creator": "c31a2e99-987d-4f65-9559-22e22ff603da"
        }
      ],
      "mtime": 1464247104413
    }
  } 
  ```   
  
