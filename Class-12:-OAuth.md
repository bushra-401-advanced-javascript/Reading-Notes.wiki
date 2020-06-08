# OAUTH2.0

- OAuth serves as a way to give users the ability to grant application access to services, without giving the application their password.
- OAuth stands for _Open Authorization_ and is an open standard for token-based authentication and authorization on the Internet.
- OAuth works by delegating user authentication to the service that hosts the user account, and authorizing third-party applications to access the user account.

# Access Code

the authorization code grant is used when an application exchanges an authorization code for an access token. After the user returns to the application via the redirect URL, the application will get the authorization code from the URL and use it to request an access token. This request will be made to the token endpoint.

