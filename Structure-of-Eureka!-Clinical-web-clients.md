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

# Specifying PKI key and proxy
Https protocol is used by Eureka! Clinical projects. To enable this, PKI key can be specified for angular development server in package.json file by providing --ssl-key and --ssl-cert options to "ng serve". An example is provided below:

_"start": "node_modules/.bin/ng serve --aot --deploy-url '' --proxy-config proxy.conf.json     --ssl 1 --ssl-key pki/key.pem --ssl-cert pki/cert.pem --open_
