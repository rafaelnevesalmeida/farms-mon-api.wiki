## References
[GraphQL JWT Refresh Token Authentication Series](https://www.youtube.com/playlist?list=PLN3n1USn4xlkWolE06ELeTW9XqGJ7oiOn)

[Diego Fernandes](https://www.youtube.com/watch?v=KKTX1l3sZGk)

[Git jsonwebtoken](https://github.com/auth0/node-jsonwebtoken)

***

* Firstly install the required modules.

`yarn add jsonwebtoken bcryptjs cookie-parser`

The strategy adopted was token refresh where we have a access toke and a refresh token
The access token grant the access to the system, this token has a short expiration time.
the refresh token has a longer expiration time and is used to verify that the user is still logged in, if it is true the tokens will be updated.

The tokens are stored in user browser cookies and are verified on every request.

The User entity has a field called logged where we store the value true when the user logged in and false when the user is logged out, this is verified in the token refresh process. Tokens are cleaned in the logged out process.