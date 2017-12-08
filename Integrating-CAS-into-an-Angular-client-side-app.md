# Overview
There is little information online about integrating CAS into client-side applications. CAS was primarily designed to support traditional apps that generate HTML server-side. Here is our process for implementing CAS authentication in a client side application.

# The Approach
In Eureka! Clinical, every client-side application in the Eureka! Clinical architecture has an associated API gateway. Eureka! Clinical API gateways provide a set of URLs that they all respond to, primarily around logging in and logging out. In our approach, the client-side application never directly logs into CAS. Instead, the client-side application loads into the browser the API gateway's `/protected/login` URL, which is configured to authenticate the user with CAS if necessary. After CAS redirects the browser back to `/protected/login`, the login page subsequently redirects the browser back to the client-side application. The browser gets a new session cookie for accessing the API gateway, which it then uses to make calls to the gateway to read and write data that requires authentication for access.

# The Details
1. When the user goes to the client-side application, call the API gateway's `/proxy-resource/users/me` endpoint. When the user is not authenticated, this will return a 400 status code. When the user is authenticated, it will return the user's profile with a 200 status code.
2. If a 400 is returned, show the user a Login link on the right side of the menu bar at the top of the screen. If the user's profile is returned, show the user's name and the user submenu.
3. Create the Login link to navigate to the API gateway's `/protected/login` URL with a query parameter, `webclient`, that passes the client side application's URL.
4. After successful authentication, the `/protected/login` page will redirect the user back to the given webclient URL.