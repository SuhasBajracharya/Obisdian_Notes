#Programming  #Networking 

HTTP (Hypertext Transfer Protocol) is a core internet protocol that defines how data exchanged between clients and server on the web. 

![[Pasted image 20260325115104.png]]

## Features

HTTP has a standard communication mechanism that enables clients and server to exchange resources efficiently over the web. 

- **Stateless:** Each request is independent, sever doesn't retain previous interactions information
- **Text-Based:** Messages are in plain text making them readable and debuggable
- **Client-Server Model:** Follows a client server architecture for requesting and serving resources
- **Request-Response**

## Methods of HTTP

| **Methods** | **Description**                                                      | **CRUD Operation** |
| ----------- | -------------------------------------------------------------------- | ------------------ |
| GET         | Retrieves data from server                                           | Read               |
| POST        | Submits data to server                                               | Create             |
| PUT         | Creates or replaces an entire resource                               | Replace            |
| PATCH       | Partially updates an existing resource (modify specific fields only) | Modify             |
| DELETE      | Removes a resource from the server                                   | Remove             |
| HEAD        | Retrieves response header only, similar to GET                       | Check              |
| OPTIONS     | Returns supported methods and communication options                  | Discover           |
| TRACE       | Echoes the request for debugging                                     |                    |
| CONNECT     | Establishes a tunnel, typically for HTTPS via proxies                |                    |

## Status Codes

| Code      | Meaning                 |
| --------- | ----------------------- |
| 100 - 199 | Informational Responses |
| 200 - 299 | Successful Responses    |
| 300 - 399 | Redirection Messages    |
| 400 - 499 | Client error Responses  |
| 500 - 599 | Server Error Responssed |
![[Pasted image 20260330122747.png]]
## HTTP Headers

### 1) General Headers

| Date       | Timestamp of the message        |
| ---------- | ------------------------------- |
| Connection | Connection  Keep-alive or close |

### 2) Request Headers 

| Host          | Target domain (required)   |
| ------------- | -------------------------- |
| User-Agent    | Browser/Client identifier  |
| Cookie        | Session & state data       |
| Authorization | Auth token (Basic,Brearer) |

###  3) Response Headers

| Server           | Web server info           |
| ---------------- | ------------------------- |
| Set-Cookie       | Assign cookies to clients |
| Server           | Web Server Info           |
| WWW-Authenticate | Auth challenge type       |

### 4) Security Headers


| Content-Security-Policy   | Restrict External Resource |
| ------------------------- | -------------------------- |
| Strict-Transport-Security | For HTTPS                  |
| Referrer-Policy           | Control referrer leakage   |
|                           |                            |
