### RESTFUL API For Files
***
+ Get all files informations<p>
  - Format<p>
  `GET /files`<p>
  - Example request<p>
  `GET 192.168.5.132/files`<p>
  - Example response<p>
  ```
  [
    {
      "path": "/mnt",
      "attribute": {
        "changetime": "2016-05-11T09:28:03.499Z",
        "modifytime": "2016-05-11T09:28:03.455Z",
        "createtime": "2015-2-20",
        "size": 4096,
        "name": "mnt"
      },
      "permission": {
        "readlist": [
          ""
        ],
        "writelist": [
          ""
        ],
        "owner": [
          "c31a2e99-987d-4f65-9559-22e22ff603da"
        ]
      },
      "children": [
        "854237a4-3582-48c1-8420-4536fa4263c7",
        "ba6823f5-9e8c-47e9-abfd-84cb5d4253ab",
        "a1514435-bba4-42f2-858d-25b6465c7c6f",
        "8a4dfc46-0820-4612-903c-7a4d050de594",
        "34f9126d-d70b-4223-af7e-49dc7d155e98",
        "05adf659-8d93-42b3-a1a9-1fc390cbfece",
        "5dfdbd62-b864-4824-9f7c-6c3cd8bf0d7e",
        "892a1943-33bd-4b7d-ae59-ec9d3d2a8094",
        "3e04af9e-4148-45ad-a60d-fbbe32d000f7",
        "5465793a-4981-48f2-baf1-e5523eccee68",
        "14871bde-3907-4338-863d-09d4c7c3f0a2"
      ],
      "parent": "",
      "type": "folder",
      "uuid": "b0e6e543-aadb-4d2d-bb28-da4027d0dba4",
      "hash": ""
    },
    {
      "path": "/mnt/1",
      "attribute": {
        "changetime": "2016-05-11T09:26:44.907Z",
        "modifytime": "2016-05-11T09:26:44.683Z",
        "createtime": "2015-3-14",
        "size": 4096,
        "name": "1"
  …
  …
  …
  ```
+ Get one file (or one folder) informations<p>
+ Download one file<p>
+ Upload one file (or one folder)<p>
+ Copy one file (or one folder) to another place<p>
+ Rename one file (or one folder)<p>
+ Move one file (or one folder) to another place<p>
+ Delete one file (or one folder)<p>