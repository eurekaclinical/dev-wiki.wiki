

# The service

## REST APIs
REST APIs that are protected by CAS are all on the `/api/protected/` path. REST APIs that are not protected by CAS are all on the `/api/` path.

The noun of a Eureka! Clinical REST API is always plural. For example, an API that accesses user profile information would be called `/api/protected/users` not `/api/protected/user`.

## Standard APIs
Eureka! Clinical provides a set of standard capabilities that should always be implemented using the same REST APIs. They are:

### User profiles

### User roles

## Data source name
The data source name follows the convention `EurekaClinical<Name>Service` using camel case.

# The webapp

## Proxying
`/proxy-resource`

## Logging in
`/protected/login`

## Logging out
`/logout`

## Getting a session
`/protected/get-session`

## Destroying a session
`/destroy-session`


# Log file
The log file name follows the convention `ec-<name>-<component>`, where `<name>` is the name of the service in all-lowercase, and `<component>` is `service` or `webapp`.

For microservices that are specific to a deployment, you may replace the `ec` prefix with another prefix that describes the deployment, for example, the name of your organization.

# The client
TODO