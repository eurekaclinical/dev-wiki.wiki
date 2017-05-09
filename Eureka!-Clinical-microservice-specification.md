# Authentication

All microservices that have protected resources for which access requires that the user has logged in must implement version 2 of the CAS protocol, described at https://apereo.github.io/cas/5.0.x/protocol/CAS-Protocol-V2-Specification.html.

# The service
The service provides REST APIs. All microservices have a service component.

## REST APIs

### Basic conventions
The noun of a Eureka! Clinical REST API is always plural. For example, an API that accesses user profile information would be called `/api/protected/users` not `/api/protected/user`.

Eureka! Clinical REST resources accept and return envelope-free JSON. Here are some REST API calls that a Eureka! Clinical service may support:

### GET all
#### Path description
REST APIs of the format `/noun`.

#### Response body
* Success: a list of all objects to which the user is authorized to see (type application/json)
* Error status: description of the reason for the error code (optional)

#### Status codes
* Success: 200.
* Invalid query parameters: 412.
* Requester does not accept content type application/json: 406.
* Any other error: 500.

### GET one
#### Path description
REST APIs of the format `/noun/{id}`, where `{id}` is a number or a string that uniquely identifies an object. The id should be a number except for read-only legacy data sources that might only have string identifiers.

#### Response body
* Success: the object uniquely identified by `{id}` (type application/json).
* Error status: description of the reason for the error code (optional).

#### Status codes
* Success: 200.
* Not found: 404.
* Forbidden (not authorized): 403 or 404, depending on sensitivity of the information.
* Invalid query parameters: 412.
* Requester does not accept content type application/json: 406.
* Any other error: 500.

### GET one by name
#### Path description
REST APIs of the format `/noun/byname/{name}`, where `{name}` is a string.

#### Response body
* Success: the object uniquely identified by `{name}` (type application/json).
* Error status: description of the reason for the error code (optional).

#### Status codes
* Success: 200.
* Not found: 404.
* Forbidden (not authorized): 403 or 404, depending on sensitivity of the information.
* Invalid query parameters: 412.
* Requester does not accept content type application/json: 406.
* Any other error: 500.

#### Comments
This convention is used when there is both a numerical id and a string that both uniquely identify an object.

### GET many
This convention uses a POST call to retrieve one or more objects at a time. This type of API is not strictly RESTful, but in some cases it is substantially more efficient to retrieve multiple objects in one call rather than execute one call per object.

#### Path description
REST APIs of the format `/noun`.

#### Request body
Unique identifiers, one per line (content type text/plain).

#### Response body
* Success: a list of the objects specified in the request body that could be found (type application/json).
* Error status: description of the reason for the error code (optional).

#### Status codes
* Success: 200.
* Request body is invalid: 400.
* Invalid query parameters: 412.
* The request body is not text/plain: 415.
* Requester does not accept content type application/json: 406.
* Any other error: 500.

### POST one
#### Path description
REST APIs of the format `/noun`.

#### Request body
The object to be created (type application/json).

#### Response body
* Success: URI that uniquely identifies the created object.
* Error status: description of the reason for the error code (optional).

#### Status codes
* Success: 201.
* JSON in the request body is invalid: 400.
* Invalid query parameters: 412.
* The request body is not JSON: 415.
* Requester does not accept content type application/json: 406.
* Any other error: 500.

### PUT one
#### Path description
REST APIs of the format `/noun/{number}` updates the uniquely specified object.

#### Request body
The object to be updated (type application/json).

#### Response body
* Success: none.
* Error status: description of the reason for the error code (optional).

#### Status codes
* Success: 204.
* JSON in the request body is invalid: 400.
* Invalid query parameters: 412.
* The request body is not JSON: 415.
* Any other error: 500.

### DELETE one
#### Path description
REST APIs of the format `/noun/{number}` delete the uniquely specified object. 

#### Response body
* Success: none.
* Error status: description of the reason for the error code (optional).

#### Status codes
* Success: 204.
* Not found: 404.
* Forbidden (not authorized): 403 or 404, depending on sensitivity of the information.
* Invalid query parameters: 412.
* Any other error: 500.

### Protecting an API
REST APIs that are protected by CAS are all on the `/api/protected/` path. REST APIs that are not protected by CAS are all on the `/api/` path.


# The webapp
The webapp is an optional component of a microservice and serves web pages. It calls a service component for any data management and/or server-side processing.

## Special URLs

* `/protected`: Pages that are protected by CAS must have a path that is prefixed with `/protected`, followed by a forward slash, followed by any other subdirectories, and finally the name of the page.
* `/proxy-resource`: the part of the URL following `/proxy-resource` is passed to a proxy, which forwards it onto a REST service.

* `/protected/login`: triggers a redirect to CAS according to the CAS version 2 protocol. When CAS redirects back to the the webapp, the webapp should create its own session and pass the session id back to the client as a cookie. Implementing this call is not necessary if the user workflow is such that the user will always be logged into CAS by the time they access the webapp.

* `/logout`: destroys the webapp's session, and triggers a redirect either to the CAS logout URL or to any specified URL (will not log the user out of CAS). Implementing this call is not necessary if the user workflow is such that the user will never log out through this webapp.

* `/protected/get-session`: assuming the user already has an active CAS session, this call gets a session for this webapp, creating one if necessary. This call returns a cookie containing the session's unique identifier.

* `/destroy-session`: destroys any active session for this webapp.

# Standard behaviors
Eureka! Clinical provides a set of standard behaviors that should always be implemented using the same REST APIs. They are:

## Users and roles
TODO