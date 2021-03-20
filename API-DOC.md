Base Url : http://localhost:8080
     #API
## Login
## Endpoint :- /login
### Type : POST
### Params :
* username: username for login  
* password : password for the username   
* Response:
* status : returns token if login is successfully else Failure
### Sample Reqs :
{"name":"arbind","password":"arbind123"}
### Sample Response :
{"token": "test123"}

## Endpoint :- /data
### Type : POST
### Params :
* data: data from arduino   
* Response:
* status : returns data from soil moisture sensor if login is successfully else Failure
### Sample Response :
{" : 25%"}