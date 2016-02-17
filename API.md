### 1. Authentification  

##### 1.1 User authentification

Request: `POST /auth`  
Request body:  
```json
{
    !"code": STRING,
    !"redirect_uri": STRING,
    !"ruber_app_id": INT,
    !"ruber_app_secret": STRING
}
```
Request headers:  
`Accept=application/json`  
`Content-Type=application/json`  
Response:  
```json
{
    !"ruber_access_token": STRING,
    !"id": INT
}
```

### 2. Groups  

Object Group

```json
{
    !"id": INT,  
    !"name": STRING,
    !"market": Market
}
```

Object Market

```json
{
    !"enabled": BOOLEAN,
    "items_count": INT
}
```

##### 2.1 Get user groups

Request: `GET /groups`  
Request params: `count`, `offset`, `!access_token`  
Request headers: `Accept=application/json`  
Response:  
```json
{
    !"count": INT,
    !"groups": Group[]
}
```

### 3. Items

Object Item  

```json
{
    !"id": INT,
    !"owner_id": NEGATIVE_INT,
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
    !"thumb_photo": STRING,
    !"date": INT,
    !"availability": INT
}
```

##### 3.1 Get all items

Request: `GET /items`  
Request params: `!owner_id` - negative integer(vk group id), `count`, `offset`, `!access_token`  
Request headers: `Accept=application/json`  
Response:  
```json
{
    !"count": INT,
    !"items": Item[]
}
```

##### 3.2 Get item

Request: `GET /items/:id`, where id is item id  
Request params: `!owner_id` - negative integer(vk group id), `!access_token`  
Request headers: `Accept=application/json`  
Response:
```json
{
    !"item": Item
}
```

##### 3.3 Delete item

Request: `DELETE /items/:id`, where id is item id  
Request params: `!owner_id` - negative integer(vk group id), `!access_token`  
Request headers: `Accept=application/json`  
Response: `HttpStatus.NO_CONTENT`(204-NO CONTENT)
