# Preconditions for Testing

### Defautl Parameters
  + Default Users: 
    - `alice`
    ```
      // first user & admin
      {
        uuid: aliceUUID,
        username: 'alice',
        password: null,
        avatar: null,
        email: null,
        isFirstUser: true,
        isAdmin: true,
        home: aliceHome,
        library: aliceLib
      }
    ```
    - `bob`
    ```
      // admin
      {
        uuid: bobUUID,
        username: 'bob',
        password: null,
        avatar: null,
        email: null,
        isAdmin: true,
        home: bobHome,
        library: bobLib
      }
    ```
   
    - `frank`
    ```
      // admin
      {
        uuid: frankUUID,
        username: 'frank',
        password: null,
        avatar: null,
        email: null,
        isAdmin: true,
        home: frankHome,
        library: frankLib
      }
    ```
    
    - `henry`
    ```
      // admin
      {
        uuid: henryUUID,
        username: 'henry',
        password: null,
        avatar: null,
        email: null,
        isAdmin: true,
        home: henryHome,
        library: henryLib
      }
    ```      
    
    - `ian`
    ```
      // admin
      {
        uuid: ianUUID,
        username: 'ian',
        password: null,
        avatar: null,
        email: null,
        isAdmin: true,
        home: ianHome,
        library: ianLib
      }
    ```      
    
    - `charlie`
    ```
      // normal user
      {
        uuid: charlieUUID,
        username: 'charlie',
        password: null,
        avatar: null,
        email: null,
        home: charlieHome,
        library: charlieLib
      }
    ```
    
    - `david`
    ```
      // normal user
      {
        uuid: davidUUID,
        username: 'david',
        password: null,
        avatar: null,
        email: null,
        home: davidHome,
        library: davidLib
      }
    ```
    
    - `jane`
    ```
      // normal user
      {
        uuid: janeUUID,
        username: 'jane',
        password: null,
        avatar: null,
        email: null,
        home: janeHome,
        library: janeLib
      }
    ```

    - `kate`
    ```
      // normal user
      {
        uuid: kateUUID,
        username: 'kate',
        password: null,
        avatar: null,
        email: null,
        home: kateHome,
        library: kateLib
      }
    ```

  + Default Drivers:

 ```
   // one owner & empty writelist & empty readlist
   {
     label: 'NO. 1',
     fixedOwner: true,
     URI: 'fruitmix',
     uuid: aliceHome,
     owner: [ aliceUUID ],
     writelist: [],
     readlist: [],
     cache: true
   }
   
   // multi-owner & empty writelist & empty readlist
   {
     label: 'NO. 2',
     fixedOwner: false,
     URI: 'fruitmix',
     uuid: aliceHome,
     owner: [ aliceUUID, bobUUID, charlieUUID, davidUUID],
     writelist: [],
     readlist: [],
     cache: true
   }
   
   // one owner & one normal user in writelist & empty readlist
   {
     label: 'NO. 3',
     fixedOwner: true,
     URI: 'fruitmix',
     uuid: aliceHome,
     owner: [ aliceUUID ],
     writelist: [ charlieUUID ],
     readlist: [],
     cache: true
   } 
   
   // one owner & empty writelist & one normal user in readlist
   {
     label: 'NO. 4',
     fixedOwner: true,
     URI: 'fruitmix',
     uuid: aliceHome,
     owner: [ aliceUUID ],
     writelist: [],
     readlist: [ charlieUUID ],
     cache: true
   }   
   
   // one owner & one normal user in writelist & one normal user in readlist
   {
     label: 'NO. 5',
     fixedOwner: true,
     URI: 'fruitmix',
     uuid: aliceHome,
     owner: [ aliceUUID ],
     writelist: [ charlieUUID ],
     readlist: [ davidUUID ],
     cache: true
   }   
   
   // one owner & one admin in writelist & empty readlist
   {
     label: 'NO. 6',
     fixedOwner: true,
     URI: 'fruitmix',
     uuid: aliceHome,
     owner: [ aliceUUID ],
     writelist: [ bobUUID ],
     readlist: [],
     cache: true
   }   
   
   // one owner & empty writelist & one admin in readlist
   {
     label: 'NO. 7',
     fixedOwner: true,
     URI: 'fruitmix',
     uuid: aliceHome,
     owner: [ aliceUUID ],
     writelist: [],
     readlist: [ bobUUID ],
     cache: true
   }     
   
   // one owner & one admin in writelist & one admin in readlist
   {
     label: 'NO. 8',
     fixedOwner: true,
     URI: 'fruitmix',
     uuid: aliceHome,
     owner: [ aliceUUID ],
     writelist: [ bobUUID ],
     readlist: [ frankUUID ],
     cache: true
   }       
   
   // one owner & two normal user in writelist & empty readlist
   {
     label: 'NO. 9',
     fixedOwner: true,
     URI: 'fruitmix',
     uuid: aliceHome,
     owner: [ aliceUUID ],
     writelist: [ charlieUUID, davidUUID ],
     readlist: [],
     cache: true
   } 
   
   // one owner & empty writelist & two normal user in readlist
   {
     label: 'NO. 10',
     fixedOwner: true,
     URI: 'fruitmix',
     uuid: aliceHome,
     owner: [ aliceUUID ],
     writelist: [],
     readlist: [ charlieUUID, davidUUID ],
     cache: true
   }   
   
   // one owner & two normal user in writelist & two normal user in readlist
   {
     label: 'NO. 11',
     fixedOwner: true,
     URI: 'fruitmix',
     uuid: aliceHome,
     owner: [ aliceUUID ],
     writelist: [ charlieUUID, davidUUID ],
     readlist: [ janeUUID, kateUUID ],
     cache: true
   }   

   // one owner & two admin in writelist & empty readlist
   {
     label: 'NO. 12',
     fixedOwner: true,
     URI: 'fruitmix',
     uuid: aliceHome,
     owner: [ aliceUUID ],
     writelist: [ bobUUID, frankUUID ],
     readlist: [],
     cache: true
   }   
   
   // one owner & empty writelist & two admin in readlist
   {
     label: 'NO. 13',
     fixedOwner: true,
     URI: 'fruitmix',
     uuid: aliceHome,
     owner: [ aliceUUID ],
     writelist: [],
     readlist: [ bobUUID, frankUUID ],
     cache: true
   }     
   
   // one owner & two admin in writelist & two admin in readlist
   {
     label: 'NO. 14',
     fixedOwner: true,
     URI: 'fruitmix',
     uuid: aliceHome,
     owner: [ aliceUUID ],
     writelist: [ bobUUID, frankUUID ],
     readlist: [ henryUUID, ianUUID ],
     cache: true
   }    
   
   // one owner & one normal user one admin in writelist & empty readlist
   {
     label: 'NO. 15',
     fixedOwner: true,
     URI: 'fruitmix',
     uuid: aliceHome,
     owner: [ aliceUUID ],
     writelist: [ charlieUUID, frankUUID ],
     readlist: [],
     cache: true
   }   

   // one owner & empty writelist & one normal user one admin in readlist
   {
     label: 'NO. 16',
     fixedOwner: true,
     URI: 'fruitmix',
     uuid: aliceHome,
     owner: [ aliceUUID ],
     writelist: [],
     readlist: [ charlieUUID, frankUUID ],
     cache: true
   }   
   
   // one owner & one normal user one admin in writelist & one normal user one admin in readlist
   {
     label: 'NO. 17',
     fixedOwner: true,
     URI: 'fruitmix',
     uuid: aliceHome,
     owner: [ aliceUUID ],
     writelist: [ bobUUID, charlieUUID ],
     readlist: [ frankUUID, davidUUID ],
     cache: true
   } 
```