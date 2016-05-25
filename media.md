get 192.168.5.132/media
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
  },... ...

get 192.168.5.132/media/05aefc9502534cac696a25e5020ae40abbc2a2bc918a9902a60673849a0857b4?type=comments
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

post 192.168.5.132/media/05aefc9502534cac696a25e5020ae40abbc2a2bc918a9902a60673849a0857b4?type=comments
{
  "__v": 0,
  "hash": "05aefc9502534cac696a25e5020ae40abbc2a2bc918a9902a60673849a0857b4",
  "creator": "c31a2e99-987d-4f65-9559-22e22ff603da",
  "datatime": 1464172655796,
  "text": "hehehehe",
  "shareid": "bbbbbbbbbbbbbbb",
  "_id": "5745806f29074af01dee5f66"
}

get 192.168.5.132/mediashare
[
  {
    "uuid": "c80cacf9-449b-42c8-8d7a-13b408266e3f",
    "latest": [
      {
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
    ]
  },
  ... ...


post 192.168.5.132/mediashare
return:
{
  "uuid": "64653de9-9a01-48a3-b345-f366c3cac54b",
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
    "album": "[\"false\"]",
    "sticky": false,
    "archived": false,
    "tags": [],
    "contents": [
      {
        "type": "media",
        "digest": "wowowo",
        "ctime": 1464174343766,
        "creator": "c31a2e99-987d-4f65-9559-22e22ff603da"
      },
      {
        "type": "media",
        "digest": "wiwiwi",
        "ctime": 1464174343766,
        "creator": "c31a2e99-987d-4f65-9559-22e22ff603da"
      }
    ],
    "mtime": 1464174343766
  }
}