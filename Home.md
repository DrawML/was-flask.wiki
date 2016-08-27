#Welcome to the was-flask wiki!

* DrawML WAS-flask REST API

| URI(default)                       | Method     | 
| ---------------------------------- |:----------:| 
| /experiment/\<user_id\>  (index)   | GET        | 
| /experiment/create                 | POST       |                           |
| /experiment/delete                 | POST       | 
| /experiment/update                 | POST       | 

-----------------------------------
### /experiment/\<user_id\>  (index)
##### Params(default) : none
##### Return value    : All experiments own by \<user_id\>
##### Description     : show all user’s experiments


-----------------------------------
### /experiment/create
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
### /experiment/udpate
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
