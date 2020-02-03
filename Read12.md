# OAuth

## OAUTH2.0

- OAuth is “an open standard for access delegation” … In other words, OAuth serves as a way to give users the ability to grant application access to services, without giving the application their password.

## How does OAuth work?
1. Application spawns the “Login Using xxx” window, asking for specific permissions.
1. User Agrees to allow this to happen.
1. Remote service (i.e. Google) contacts the application with a one-time-use Code
1. The application calls back to a special address on the remote service to exchange that `Code` for a `Token`.
1. Once the token has been granted, the application will then be able to contact the remote service, using that Token to access information on behalf of the user.
- **The `token` is the user**

## Access Code
- variables are part of the initial request as a query string to the authorization:
  - `response_type=code` indicates that your server wants to receive an authorization code.
  - `client_id=<your client id>` tells the authorization server which app the user is granting access to.
  - `redirect_uri=<your redirect uri>` tells the auth server which server endpoint to redirect to.
  - `scope=<list of scopes>` tells the auth server what you want the user to give access to.
  - `state=<anything you want>` a place where you can store info to pass to your server if you want

## Access Token

- Once you have an access code,you can exchange it for an access token by making a `POST` request to the authorization server and providing the following information:
  - `grant_type=authorization_code`.
  - `code=<the code your received`.
  - `redirect_uri=REDIRECT_URI` must be same as the redirect URI your client provided.
  - `client_id=<your client id>` tells the authorization server which application is making the requests.
  - `client_secret=<your client secret>` authenticates that the application making the request is the application registered with the `client_id`.
  - Once you get an access token, you can use it to make API calls to the service on behalf of that user.
