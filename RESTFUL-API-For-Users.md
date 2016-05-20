### Document

***

+ **Get all files informations???**<p>
  - Format<p>
  `GET /document`<p>
  `PS: headers section has to include 'Authorization=JWT <token number>'`<p>
  - Example request<p>
  `GET 192.168.5.132/document`<p>
  - Example response<p>
  ```
  [
    {
      "uuid": "bfdb73ab-c5f5-4d0b-8d45-4866b01c6389",
      "lhash": "fbce732f74d83b3d26ea403b2fbcb2b83d77094bfa30708d4b02f2f29f88fa5b"
    },
    {
      "uuid": "c50fc7ac-9ba6-4c95-b02c-7abcd703bfb7",
      "lhash": "3b36528c6eec5a881e24add2fddca73554b39af56e49d06c2ebcd5f8ffc66b16"
    },
    {
    "uuid": "02ce9b35-4cea-4cf5-b0d7-7e7ce2c73add",
    "lhash": "c421bc3bd83bbe28dd6cd546ad44daf56a5e7fb78b364361a9796206c3f495ed"
    },
  …
  …
  …
  ```

+ **Get one file informations???**<p>
  - Format<p>
  `GET /document/<uuid>?type=listdetail`<p>
  `PS:`<p>
  `a. headers section has to include 'Authorization=JWT <token number>'`<p>
  `b. <uuid> is a designated file's uuid`<p>
  - Example request<p>
  `GET 192.168.5.132/document/f0804196-a33c-4760-bead-68bcaefb6494?type=listdetail`<p>
  - Example response<p>
  ```
  {
    "hash": "f0df1aac2d9554884ba5ab7b83b4965d867a1fb3e56b500e7ba842d84ff4c8c9",
    "data": {
      "lastmodifytime": 1463392959855,
      "createtime": 1463392959855,
      "owner": "c31a2e99-987d-4f65-9559-22e22ff603da",
      "version": "0.1.G513b",
      "permission": "public",
      "doctype": "album",
      "content": {
        "title": "0000",
        "desc": "00000000000",
        "items": [
          {
            "uuid": "4026661934DC81253A9C2268A182DE937B28A4121493F7E692131FDB71112A56",
            "type": "media"
          },
          {
            "uuid": "132E32B394FDBB56B9FE1DD7D79BBD7F63E0E27FC7484F0BF473F9E02AE1110B",
            "type": "media"
          },
          {
            "uuid": "a3e16fedcc118c507c5c457cdd2addda25fba3083ec36cb94d64b30d7b593b79",
            "type": "media"
          },
          {
            "uuid": "DE54FEE9832FE61A55780AAED3CE056C67547CBE927967C22AD445272B32904A",
            "type": "media"
          }
        ]
      }
    }
  }
  ```