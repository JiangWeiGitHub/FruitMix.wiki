### Media Share

***

+ **Get informations of all media share**<p>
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
  
+ **Get uuid & internal id of all media share**<p>
  - Format<p>
  `GET /mediashare?format=key`<p>
  `PS: headers section has to include 'Authorization=JWT <token number>'`<p>
  - Request Example<p>
  `GET 192.168.5.132/mediashare?format=key`<p>
  - Response Example<p>
  ```
  [
    {
      "uuid": "c80cacf9-449b-42c8-8d7a-13b408266e3f",
      "latest": "57442e44e729a8930183e4b1"
    },
    {
      "uuid": "992b4115-b0cc-4216-a5c0-56b0740c6459",
      "latest": "57442e5ce729a8930183e4b3"
    },
    ...
  ```    

+ **Get all media share after given utc time**<p>
  - Format<p>
  `GET /mediashare?after=<utc_time>`<p>
  `PS:`<p>
  `a. headers section has to include 'Authorization=JWT <token number>'`<p>
  `b. <utc_time> is all milliseconds since 1970-01-01 00:00:00 UTC'`<p>
  - Request Example<p>
  `GET 192.168.5.132/mediashare?after=1464341445000`<p>
  - Response Example<p>
  ```
  [
    {
      "uuid": "c80cacf9-449b-42c8-8d7a-13b408266e3f",
      "latest": {
        "_id": "57442e44e729a8930183e4b1",
        "docversion": "1.0",
        "creator": "c31a2e99-987d-4f65-9559-22e22ff603da",
        "sticky": false,
        "archived": false,
        "mtime": 1464086084272,
        "contents": [
          {
            "type": "media",
            "digest": "aaaaa",
            "ctime": 1464086084272,
            "creator": "c31a2e99-987d-4f65-9559-22e22ff603da"
          },
          {
            "type": "media",
            "digest": "bbbbba",
            "ctime": 1464086084272,
            "creator": "c31a2e99-987d-4f65-9559-22e22ff603da"
          }
        ],
        "tags": [],
        "viewers": [
          "b",
          "c"
        ],
        "maintainers": [
          "c31a2e99-987d-4f65-9559-22e22ff603da"
        ]
      }
    },
    ...
  ```

+ **Get uuid & internal id of all media share after given utc time**<p>
  - Format<p>
  `GET /mediashare?format=key&after=<utc_time>`<p>
  `PS:`<p>
  `a. headers section has to include 'Authorization=JWT <token number>'`<p>
  `b. <utc_time> is all milliseconds since 1970-01-01 00:00:00 UTC'`<p>
  - Request Example<p>
  `GET 192.168.5.132/mediashare?format=key&after=1464341445000`<p>
  - Response Example<p>
  ```
  [
    {
      "uuid": "c80cacf9-449b-42c8-8d7a-13b408266e3f",
      "latest": "57442e44e729a8930183e4b1"
    },
    {
      "uuid": "992b4115-b0cc-4216-a5c0-56b0740c6459",
      "latest": "57442e5ce729a8930183e4b3"
    },
    ...
  ```

+ **Get one single media share informations**<p>
  - Format<p>
  `GET /mediashare/<uuid>`<p>
  `PS:`<p>
  `a. headers section has to include 'Authorization=JWT <token number>'`<p>
  - Request Example<p>
  `GET 192.168.5.132/mediashare/c80cacf9-449b-42c8-8d7a-13b408266e3f`<p>
  - Response Example<p>
  ```
  {
    "uuid": "c80cacf9-449b-42c8-8d7a-13b408266e3f",
    "docversion": "1.0",
    "creator": "c31a2e99-987d-4f65-9559-22e22ff603da",
    "viewers": [
      "b",
      "c"
    ],
    "sticky": false,
    "archived": false,
    "tags": [],
    "contents": [
      {
        "creator": "c31a2e99-987d-4f65-9559-22e22ff603da",
        "ctime": 1464086084272,
        "digest": "aaaaa",
        "type": "media"
      },
      {
        "creator": "c31a2e99-987d-4f65-9559-22e22ff603da",
        "ctime": 1464086084272,
        "digest": "bbbbba",
        "type": "media"
      }
    ],
    "mtime": 1464086084272
  }
  ```

+ **Get all media share which belong to only one creator**<p>
  - Format<p>
  `GET /mediashare/<creator_uuid>`<p>
  `PS:`<p>
  `a. headers section has to include 'Authorization=JWT <token number>'`<p>
  - Request Example<p>
  `GET 192.168.5.132/mediashare/c31a2e99-987d-4f65-9559-22e22ff603da`<p>
  - Response Example<p>
  ```
  [
    "a1e6b4620a0403f724069d968d94712a0cfa7c66915b5548e98b367c760a094d",
    "a1e6b4620a0403f724069d968d94712a0cfa7c66915b5548e98b367c760a094d",
    "8dd41813da83ba369bd6686277eda17850180874433b06eda4b84c6768172064",
    "d42985ee286bdf1cff1c8ab144367a7d73260149e1b1b430f49a9487b47dd7ee",
    "d74e0ffbab73c76f64e78049b35ea7b03dbe485e7848e9fee68e373aab2e1c40",
    ...
  ```