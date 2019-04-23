Install the client library using npm:

`npm install --save simple-oauth2`

Create your client

`// Set the configuration settings`
`const credentials = {`

  `client: {`

    `id: '<client-id>',`

    `secret: '<client-secret>'`

  `},`
  `auth: {`
    `tokenHost: 'https://api.oauth.com'`
  `}`
`};`

`// Initialize the OAuth2 Library`
`const oauth2 = require('simple-oauth2').create(credentials);`


