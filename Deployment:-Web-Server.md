## NOTE: ⚠️  This page is under construction and the information here might be incomplete. Please reach out to us if you have any queries.

# Web Server
Deploying to webserver is as simple as serving the static files we built. Although, Since 100ms-web uses [React-router](https://reactrouter.com/en/main) for routing, we need to tell our webserver to forward the route requests to the app. The following example uses [Nginx](https://www.nginx.com/) to demonstrate this but the mechanism is similar for other webservers too. Please refer to specific server docs for further info.