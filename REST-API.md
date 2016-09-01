# DrawML WAS-flask REST API

| URI(default)                        | Method     | Description                | Default   |
| ----------------------------------  |:----------:| -------------------------- | --------  |
| /                                   | GET        | redirect to index          |           |
| /index                              | GET        | initial page               |           |
| /experiment/\<user_id\>             | GET        | get all user's exp         | index     |
| /experiment/\<user_id\>/\<exp_name\>| GET        | get specific exp           | index, '' |
| /experiment/                        | POST       | create exp                 |           |
| /experiment/\<user_id\>/\<exp_name\>| PATCH      | update exp                 |           |
| /experiment/\<user_id\>/\<exp_name\>| DELETE     | delete exp                 |           |
| /experiment/run                     | POST       | run exp                    |           |
| /data/upload                        | GET        | show upload form           |           |
| /data/upload                        | POST       | upload new file            |           |
| /data/\<user_id\>                   | GET        | get all user's data files  | index     |
| /data/\<user_id\>/\<data_name\>     | GET        | get specific data file     | index, '' |
| /data/\<user_id\>/\<data_name\>     | DELETE     | delete data                |           |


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
### /experiment/userid/exp_name (DELETE)
##### Params(default) : none
##### Return value    : 
##### Description     : 


-----------------------------------
### /experiment/userid/exp_name (PATCH, update)
##### Params(default) : 
```javascript
{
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


-----------------------------------
### /experiment/run (POST)
##### Params(default) : 
```xml
<experiment>
    <input>

    </input>
    <model>
        <type>logistic_regression</type>
        <initializer>
            <type>random_uniform</type> <!-- valid type -->
            <min>-1.0</min>     <!-- float -->
            <max>1.0</max>    <!-- float -->
        </initializer>
        <optimizer>
            <type>gradient_descent</type>           <!-- valid type -->
            <learning_rate>0.01</learning_rate>     <!-- float -->
        </optimizer>
        <regularization>
            <enable>true</enable>
            <lambda>0.0</lambda>
        </regularization>
        <training_epoch>1024</training_epoch>     <!-- unsigned -->
    </model>
</experiment>
```
##### Return value    : 
##### Description     : 



Reference
http://blog.mwaysolutions.com/2014/06/05/10-best-practices-for-better-restful-api/