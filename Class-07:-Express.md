# Express

- Express is a routing and middleware web framework
- Routing refers to how an application’s endpoints (URIs) respond to client requests
  - request --> parameters or query strings
  - response --> sending data back to the browser
- An Express application is essentially a series of middleware function calls

# Middlewares

- Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle
- Middlewares are used for:
  - logging
  - Dynamic Model Loading
  - Browser
  - location
  - specific content and consistent data transition
- **Note:**  
If the current middleware function does not end the request-response cycle, it must call next() to pass control to the next middleware function. Otherwise, the request will be left hanging

