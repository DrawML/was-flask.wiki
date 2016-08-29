# DrawML WAS-flask REST API

| URI(default)                        | Method     | Description |
| ----------------------------------  |:----------:| ----------- |
| /experiment/\<user_id\>  (index)    | GET        | get all user's exp            |
| /experiment/\<user_id\>/\<exp_name\>| GET        | get specific exp            |
| /experiment/                        | POST       | Create      |
| /experiment/                        | PUT        | Update      |

-----------------------------------
### /experiment/\<user_id\>  (index)
##### Params(default) : none
##### Return value    : All experiments own by \<user_id\>
##### Description     : show all user’s experiments


-----------------------------------
### /experiment/  (POST, create)
##### Params(default) : 
```javascript
{
  "exp_data":{
    "name": "myexp",
    "user_id": "user1",
    "drawing":"febric...",
    "xml": "<experiment>..</experiment>",
    "input": 2048
  }
}
```
##### Return value    : 
##### Description     : 


-----------------------------------
### /experiment/delete
##### Params(default) : 
```javascript
{
  "exp_data":{
    "name": "myexp",
    "user_id": "user1"
  }
}
```
##### Return value    : 
##### Description     : 


-----------------------------------
### /experiment/ (PUT, update)
##### Params(default) : 
```javascript
{
  "exp_name":"myexp_before",
  "exp_data":{
    "name": "myexp_after",
    "user_id": "user1",
    "drawing":"febric..",
    "xml": "<experiment>..</experiment>",
    "input": 2048
  }
}
```
##### Return value    : 
##### Description     : 



Reference
http://blog.mwaysolutions.com/2014/06/05/10-best-practices-for-better-restful-api/