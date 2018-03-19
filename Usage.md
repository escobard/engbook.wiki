### IMPORTANT - AS OF V0.3 THESE COMMANDS DO NOT INCLUDE FRONT END OPERATIONS - WILL ADD DOCUMENTATION FOR THIS BEFORE V0.45

### Server Side

All these commands are assuming you are within the server directory. To access the server directory from the parent directory use the following command:

```
$ cd server
```

#### Development

To initiate normal server runtime:

```
$ node server
```

To initiate nodemon for continous server development:

```
$ npm run dev
```

To initiate the database:

```
The user must either host the database locally, (to expand on local later) or host the DB through [https://mlab.com/]
```

#### Testing

##### Server

To test the server components (with continous development as of v0.2), type the following command :

```
$ npm test
```

Note that the server components will NOT test unless the database URL has been configured within:

```
$ tests/config.js
```

##### Client

This assumes the user is within the client side directory. To run tests on the client side, run the following command:

```
$ cd client
```

Testing will be done with jest snapshots for most components, and with helpers for the redux side. 

Redux testing to come later, with the addition of propTypes defaultProps for jest component testing.

For continuous test development:

```
$ npm test
```

To clear obsolete snapshots, and ensure all tests pass run:

```
$ npm run jest -- -u
```

(expand on production installation, etc)

To run this application on production:

* Download the Heroku CLI: [https://devcenter.heroku.com/articles/heroku-cli](https://devcenter.heroku.com/articles/heroku-cli)

* Proper production instructions coming later
