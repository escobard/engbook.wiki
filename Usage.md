## Application Usage

This wiki assumes that you have already gone through the basic installation process outlined in the [installation wiki](https://github.com/escobard/engbook/wiki/Installation).

This document is split up into several areas, each with detailed instructions on how to use, test, develop, and deploy both the client and server applications.

### Server Side

All these commands are assuming you are within the parent directory. 

To initiate normal server runtime:

```
$ node start
```

#### Development

To initiate nodemon for continous server development:

```
$ npm run server
```

For instructions on how to set up the mongoDB application please head to the [installation wiki](https://github.com/escobard/engbook/wiki/Installation) 

#### Testing

**Note that the server components will NOT test unless the database URL has been configured within:**

```
$ tests/config.js
```

To initiate the testing runtime with mocha:

```
$ npm run test
```

To initate tests with minimal descriptions with mocha:

```
npm run testmin
```
 

### Client

This assumes the user is within the client side directory. To run tests on the client side, run the following command:

```
$ cd client
```


#### Development

```
$ npm start OR yarn start
```


#### Testing

Testing will be done with jest snapshots for most components, and with helpers for the redux side. 

Redux testing to come later, with the addition of propTypes defaultProps for jest component testing.

For basic test runtime:

```
$ npm run test
```

For continuous test development:

```
$ npm run jest watch
```

To clear obsolete snapshots, and ensure all tests pass run:

```
$ npm run jest clean
```


### Running the server and the client together with concurrently:

All these commands are assuming you are within the parent directory. 

To install both the client and the server:

```
$ npm run init
```

To run both the client and the server for continous development:

```
$ npm run dev
```

### Running the webhook server with localtunnel

Runs the webhook server with localtunnel to collect mail data

```
npm run webhook
```