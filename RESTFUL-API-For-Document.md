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
      "uuid": "15f92ecb-10a5-4f4d-9b5c-f30e8a3d9ffd",
      "lhash": "fe331ee553ace21cdb859bbefd04c5011537b27b68f123a3b989e767117d21f1"
    },
    {
      "uuid": "e44c0d6b-03a8-4e53-b043-ed707bf47779",
      "lhash": "6fe7885ad40fcf6448722a716e2b4c4197fa8220a441072270b86fae1acc9d79"
    },
    {
      "uuid": "f0804196-a33c-4760-bead-68bcaefb6494",
      "lhash": "3c6debda02ed83b098e4fc974fc46ad4c7764b4b5b7f335b0ed22a0eb25a0fdf"
    },
    {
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
    "hash": "fcf62ad09f7b97e75580f48285283d060d3135abfb5f0cb1e907bc0ecbf08f6e",
    "data": {
      "lastmodifytime": 1463380922296,
      "createtime": 1463380922296,
      "owner": "c31a2e99-987d-4f65-9559-22e22ff603da",
      "content": {
        "items": [
          {
            "uuid": "ff55de301c969ea437e8a3190a776a6f1afb8233482b89357c77c539082da36e",
            "type": "media"
          },
          {
            "uuid": "c8c46f623a1f066d16728eb4332871ce5b85e386a899a7be8304fac192c846e6",
            "type": "media"
          },
          {
            "uuid": "9f78a2a69d6f8a6f2939b519d35730f268071006790407d62e9bf4044e1b714c",
            "type": "media"
          }
        ],
        "desc": "hello",
        "title": "world"
      },
      "doctype": "album",
      "permission": "",
      "version": "0.1.G513b"
    }
  }
  ```