### Media

***

+ **Get all media informations**<p>
  - Format<p>
  `GET /media`<p>
  `PS: headers section has to include 'Authorization=JWT <token number>'`<p>
  - Request Example<p>
  `GET 192.168.5.132/media`<p>
  - Response Example<p>
  ```
  [
    {
      "createtime": "2016-05-25T10:34:58.202Z",
      "changetime": "2016-05-25T10:34:58.202Z",
      "modifytime": "2016-05-25T10:15:00.578Z",
      "size": 44125593,
      "name": "1.mp4",
      "hash": "55c78ef86d83e8c3ef427cdc124eb9fe4532d3a143b616e02316c0d2e46779fe",
      "detail": ""
    },
    {
      "createtime": "2016-05-25T10:35:04.142Z",
      "changetime": "2016-05-25T10:35:04.142Z",
      "modifytime": "2016-05-23T09:48:43.458Z",
      "size": 399001,
      "name": "5676623e63a87e4a2a27a547864f3805.jpg",
      "hash": "e1c161620f4b0b819a3b769c446c6972722e5bf3b92f81eb1f5d5207540771e1",
      "detail": {
        "height": 942,
        "width": 610
      }
    },
  ...
  ```

+ **Get one media's all comments**<p>
  - Format<p>
  `GET /<hash>?type=comments`<p>
  `PS:`<p>
  `a. headers section has to include 'Authorization=JWT <token number>'`<p>
  `b. <hash> is a designated media's hash number`<p>
  - Request Example<p>
  `GET 192.168.5.132/media/05aefc9502534cac696a25e5020ae40abbc2a2bc918a9902a60673849a0857b4?type=comments`<p>
  - Response Example<p>
  ```
  [
    {
      "creator": "c31a2e99-987d-4f65-9559-22e22ff603da",
      "datatime": 1464172608268,
      "text": "nihao",
      "shareid": "aaaaaaaaaaaaaa"
    },
    {
      "creator": "c31a2e99-987d-4f65-9559-22e22ff603da",
      "datatime": 1464172655796,
      "text": "hehehehe",
      "shareid": "bbbbbbbbbbbbbbb"
    }
  ]
  ```

+ **Add a new comments to designated media**<p>
  - Format<p>
  `POST /<hash>?type=comments`<p>
  `PS:`<p>
  `a. headers section has to include 'Authorization=JWT <token number>'`<p>
  `b. <hash> is a designated media's hash number`<p>
  `C. body section has to include 'text=<your_comments>' & 'shareid=<share_id>' fields (<your_comments> is the contents of your comments,<share_id> is the shareid which created from server, you can get it from 'media share api')`<p>
  - Request Example<p>
  `POST 192.168.5.132/media/05aefc9502534cac696a25e5020ae40abbc2a2bc918a9902a60673849a0857b4?type=comments`<p>
  - Response Example<p>
  ```
  {
    "__v": 0,
    "hash": "05aefc9502534cac696a25e5020ae40abbc2a2bc918a9902a60673849a0857b4",
    "creator": "c31a2e99-987d-4f65-9559-22e22ff603da",
    "datatime": 1464172655796,
    "text": "hehehehe",
    "shareid": "bbbbbbbbbbbbbbb",
    "_id": "5745806f29074af01dee5f66"
  }
  ```