# HTTP

- HTTP stands for _Hyper Text Transfer Protocol_
- HTTP is the foundation of web communication, and it is a stateless request-response protocol that specifies the communication rules for transferring information on the web
- the HTTP specifications define how requests and responses should be formatted
- HTTP can serve `.html` files, and also transfer `.json` and `.xml` files, as well as images and videos and others
- applications built using HTTP are subject to the client-server computing model  
  - server: a host that provides a service
  - client: a host that requests to that service

![the client-server model](https://webcoursify.github.io/resource/clientserver.png)


***

# HTTP Requests — 1-1 HTTP Requests

![1-1 HTTP Request](https://images.slideplayer.com/17/5320369/slides/slide_1.jpg)

### 1-1 HTTP Requests Formatting:
- the first line of the request contains the `METHOD`, `URL`, and `HTTP VERSION`
- the following lines are the request `HEADERS`
- each `Header` takes a new line
- a `Header` is a  `key: value` pair, or if a key has more that one value `key: value1; value2; value3` 
- the `Headers` section is terminated with an empty line

### HTTP Methods:
HTTP Body | `GET`  | `HEAD` | `POST` | `PUT` | `DELETE` | `CONNECT` | `OPTIONS` | `TRACE` | `PATCH` |
----------|--------|--------|--------|-------|----------|-----------|-----------|---------|---------|
Request Body | ❌ | ❌ | ✔ | ✔ | ❌ | ✔ | Optional | ❌ | ✔ |
Response Body | ✔ | ❌ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |

![HTTP Request Methods](https://2.bp.blogspot.com/-ATf_71UvxkI/V6iZSnciLLI/AAAAAAAAAfg/FyeGcATjy2UTUiwDT0nRFeB99Mqs1CagQCLcB/s1600/http-14-638.jpg)


***

# HTTP Response — 1-1 HTTP Response

![1-1 HTTP Response](https://images.slideplayer.com/17/5320369/slides/slide_2.jpg)

### 1-1 HTTP Response Formatting:
- the first line of the request contains the `HTTP VERSION`, `STATUS CODE`, and `STATUS MESSAGE`
- the following lines are the request `HEADERS`
- each `Header` takes a new line
- a `Header` is a  `key: value` pair, or if a key has more that one value `key: value1; value2; value3` 
- the `Headers` section is terminated with an empty line
