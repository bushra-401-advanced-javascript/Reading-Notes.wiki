# API Server

- API stands for _Application Programming Interface_
- an API is a web application that allows users to create and expose data APIs from data, without the need for custom development

# Router method — Router.param(name, callback)

- adds callback triggers to route parameters, where name is the name of the parameter and callback is the callback function
- the callback function parameters:  
  - req  
request Obj
  - res  
response Obj
  - next  
indicates the next middleware function
