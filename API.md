### 1. Authentification  

##### 1.1 User authentification

Request: `POST /auth`  
Request body:  
```json
{
    !"code": STRING,
    !"redirectURI": STRING,
    !"ruberAppId": INT,
    !"ruberAppSecret": STRING
}
```
Request headers:  
`Accept=application/json`  
`Content-Type=application/json`  
Response:  
```json
{
    !"ruberAccessToken": STRING,
    !"vkId": INT
}
```

### 2. Groups  

Object Group

```json
{
    !"vkId": INT,  
    !"name": STRING,
    !"market": Market
}
```

Object Market

```json
{
    !"enabled": BOOLEAN,
    "itemsCount": INT
}
```

##### 2.1 Get user groups

Request: `GET /groups`  
Request params: `count`, `offset`, `!accessToken`  
Request headers: `Accept=application/json`  
Response:  
```json
{
    !"totalCount": INT,
    !"groups": Group[]
}
```

### 3. Items

Object Item  

```json
{
    !"id": INT,
    !"ownerId": NEGATIVE_INT,
    !"title": STRING,
    !"description": STRING,
    !"price": {
           !"amount": INT,
           !"currency":{
                !"id": INT,
                !"name": STRING
           },
           !"text": STRING
    },
    !"category": {
        !"id": INT,
        !"name": STRING,
        !"section": {
            !"id": INT,
            !"name": STRING
        }
    },
    !"thumbPhoto": STRING,
    !"date": INT,
    !"availability": INT
}
```

##### 3.1 Get items

Request: `GET /items`  
Request params: `!ownerId - отрицательное число, id группы vk`, `count`, `offset`, `!accessToken`  
Request headers: `Accept=application/json`  
Response:  
```json
{
    !"totalCount": INT,
    !"items": Item[]
}
```