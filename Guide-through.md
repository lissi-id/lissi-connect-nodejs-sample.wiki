# Overview
This guide through page presents and highlights the working process of the components of the nodeJS application.

**Core component tree**
- `app.js`
- routes
  - `index.js`
  - `auth.js`
  - `user.js`
- strategies
  - `lissiOIDC.js`
- middleware
  - `issuanceSession.js`
- view
 - `index.ejs`
 - `error.ejs`
 - `user.ejs`

------

## **`app.js`**

Represents the entry point of the application from where all the shared middleware are defined.\
Most importantly one must first use 

    const cookieParser = require('cookie-parser');
    const session = require('express-session');
    const passport = require('passport');

Then define the desired strategy

    require('./strategies/lissiOIDC')

> The following section will provide more details about how to setup correctly the strategy using lissi-connect

    app.use(cookieParser());
    app.use(
      session({
        secret: 'Lizard Wizard',
        resave: false,
        saveUninitialized: false,
      })
    );
sets up the express session middleware