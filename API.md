### 1. Authentification  

##### 1.1 User authentification

Request: `POST /auth`  
Request Body:  
```json
{
    !"code": STRING,
    !"redirectURI": STRING,
    !"ruberAppId": INT,
    !"ruberAppSecret": STRING
}
```
Request Headers:  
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
Request Params: `count`, `offset`, `!accessToken`  
Request Headers: `Accept=application/json`  
Response:  
```json
{
    !"totalCount": INT,
    !"groups": Group[]
}
```