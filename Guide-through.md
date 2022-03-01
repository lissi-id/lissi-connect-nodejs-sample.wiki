# Overview
This guide through page presents and highlights the working process of the components of the nodeJS application.

**Component tree**
- `app.js`
- routes
  - `index.js`
  - **`auth.js`**
  - `user.js`
- strategies
  - **`lissiOIDC.js`**
- middleware
  - **`issuanceSession.js`**
- view
 - `index.ejs`
 - `error.ejs`
 - `user.ejs`

This guide page focuses only on the marked files as they contains information to properly setup the connection to lissi-oidc
------

## **`strategies/lissiOIDC.js`**
This file defines and configures the passport strategy to a successful connection to lissi-oidc. We are using the pre-configured [`openid-client`](https://www.passportjs.org/packages/openid-client/) strategy to retrieves the information about the issuer through `.web-finger` URLS specified by the issuer using the `Issuer.dicover([issuer])` method

> Note that these information are fetched asynchronously. Therefore we recommend to nest the strategy configuration in an asynchronous block\
    <pre>(async(err) => {
      &nbsp;&nbsp;if(err){
        &nbsp;&nbsp;&nbsp;&nbsp;console.log(err)
      &nbsp;&nbsp;}
      &nbsp;&nbsp;// Rest of the configuration below
    })();</pre>

    const {Issuer} = require('openid-clien');
    
    const issuer = await Issuer.discover(process.env.ISSUER);

`issuer` now hold the required information about the client required to setup the strategy. However some information about the client cannot be fetched from the .web-finger urls and must be specified (Client_id/secret and redirection URIs)

    const client = new issuer.Client({
        client_id: process.env.CLIENT_ID,
        client_secret: process.env.CLIENT_SECRET,
        redirect_uris: [ 'http://localhost:3000/auth/callback' ]
    });

The generation of a `nonce` is required by lissi-oidc. to do so we call upon the `generators` object from the `openid-client` strategy

     const {generators} = require('openid-client');

     const nonce = generators.nonce();

By default the response-type is set to `code` as for the code flow used by lissi-oidc however we must deactivate the usage of PKCE not supported.
 
And finally set the right scope to `'openid profile vc-authn'` as we define the strategy

    const strategy = new Strategy({ 
      client,
      usePKCE : false,
      sessionKey: 'passport',
      params:{
        scope : 'openid profile vc_authn',
        nonce,
      } }, (tokenSet, done) => {
        return done(null, tokenSet.claims());
    });

As for all passport strategy definition we must define both functions to (de)serialize the user information received. The minimum implementation displaying the user information defined in the claims of the received token 

    passport.serializeUser(function(user, done) {
      done(null, user);   
    });
    passport.deserializeUser(function(user, done) {
        done(null, user);
    });

Finally we specify to passport to used the defined strategy as a middleware. Naming the strategy is optional but a good practices as multiple strategies can be defined.
    passport.use('oidc', strategy);

------

## **`middleware/issuanceSession.js`**

An issuance session identifier is required for user registration using lissi-oidc. The `issuanceSession` act as a middleware and connects to the lissi-oidc API to get the required field `issuance-session-id`. The lissi-oidc `POST` defines a body value example as follow 

    {
      "subjectIdentifier": "string",
      "claims": {
        "additionalProp1": "string",
        "additionalProp2": "string",
        "additionalProp3": "string"
      },
      "credentialDefinitionId": "string"
    }

The subjectIdentifier is a uuid identifier randomly generated using the uuidv4 node package

    const { uuid } = require('uuidv4');
    const userId = uuid()

> This module will be deprecated in the future in favour of module uuid. Most of the functionality of this module is already included in uuid since version 8.3.0, so most of the functions of this module have already been marked as deprecated.

The claims must follow the Credential definition template related to credentialDefinitionId.

    const issuanceSession = {
      subjectIdentifier : userId,
      claims:{
        "First Name": req.query.firstName,
        "Last Name": req.query.lastName,
        "E-Mail": req.query.email,
        "User ID": userId
      },
      credentialDefinitionId: process.env.CREDENTIAL_DEFINITION_ID
    }

The user informations are retrieved from the request parameter either passed through the url or the body object depending on the implementation choice.

Afterward we construct an axios `POST` request to with the issuanceSession object passed to the body of the request

    const axios = require('axios');
    const result = await axios.post('https://auth.lissi.io/api/issuance-sessions', issuanceSession)
    .catch(e =>{
        console.error(e)
    })

Before calling on the next middleware function we modify the request object by adding a `issuance-session-id` field to `res.locals` as conventionally advised

    res.locals.isssuance_session_id = results.data.id;
    next();

------

## **`routes/auth.js`**

The `auth.js` route file relies on both previously detailed files. It make use of the defined `'oidc'` passport strategy for authenticating the user (Login & Register). Although the register methods relies on the `getIssuanceSession` middleware function to get the required `issuance _session_id` to register a new user through lissi-oidc. 

The authentication route file exposes two user authentication routes, a callback route as well as a logout route. The following diagrams shows how the routes are accessed through in the NodeJS sample.

![lissiOIDC](https://user-images.githubusercontent.com/26570586/156165257-458b229e-7ee5-4328-9d09-976d8d05b094.png)

### *GET /login*
Calls on the passport authentication middleware redirecting the user to the lissi-oidc page from where the QR-code can be scanned. The presentation configuration identifier must be set in the custom parameters, presenting the requested attributes and predicates required by the  RP (Relying party).  

    passport.authenticate('oidc', {presentation_configuration_id:process.env.PRESENTATION_CONFIG_ID})

### *GET /register*
Accessed after the user correctly filled the form with his information. the getIssuanceSessionId intercepts and treats the information provided by the user to get an issuance session Identifier from lissi-oidc. the second middleware function checks the presence of the `issuance_session_id` field in `res.locals` and append it as a custom parameters. Same as for the login function the user is redirected to the lissi-oidc page from where the QR-code can be scanned

### *POST /logout*
Correctly cleanse the user information from the session states and redirect the user to the homepage.

### Special Note for `routes/user.js`
The route is protected through a middleware function that ensure that the user is correctly logged in. User information correctly set in the session states

    const ensureLoggedIn = require('connect-ensure-login').ensureLoggedIn;
    router.get('/', ensureLoggedIn('/'), (req, res) => {
      res.render('users', { user: req.user });
    });
