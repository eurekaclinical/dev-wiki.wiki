# Configuring web client
The webclient is configurable through a config.json file. For Angular2, this file is typically saved under assets folder. The webclient makes http call to retrieve this file. Since this call is asynchronous, Promise/Observable needs to be used for calls that need configurable parameters from config.json file.
# Log in process
Suppose {{webapp}} is the backend base url
1. Make http call to {{webapp}}/protected/get-session 
2. Make http call to {{webapp}}/proxy-resource/users/me, if the user is logged in this will return user information such as name etc.
3. Make http call to {{webapp}}/protected/get-session-properties to get session idle time, system will time out if the user is idle for too long.

[Click here for more information about these end points](https://github.com/eurekaclinical/dev-wiki/wiki/Eureka!-Clinical-microservice-specification#special-urls)
# Log out process
1. Make http call {{webapp}}/destroy-session
2. redirect web browser to a configurable SSO (such as CAS) logout url read from config.json.

[Click here for more information about these end points](https://github.com/eurekaclinical/dev-wiki/wiki/Eureka!-Clinical-microservice-specification#special-urls)
