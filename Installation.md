## Installation

Clone the repository from:

```
$ git clone https://github.com/escobard/engbook.git
```

### Install NPM dependencies:

Make sure you are on the top level repository, run:

```
$ npm run init
```

## External Services

### MongoDB setup

To run this application you can either create a database online on mlab (recommended) or set up mongoDB and roboMongo locally.

#### mlab installation

	1) Create your free account at [https://mlab.com](https://mlab.com)
	2) Create your DB within the dashboard (possibly provide visual references in the future)
	3) Create your users, and set the priviledges to your DB.
	4) Copy the URI from the database main page (/databases/database_name) to your clipboard.
	5) Navigate to the /constants folder, and open the config.sample.js file.
	6) Replace the mongoURI with your own, success!
	7) Rename config.sample.js file to EXACTLY config-dev.js

#### local installation

	1) Download the [community server](https://www.mongodb.com/download-center#community)
	2) Download [roboMongo](https://robomongo.org/download)
	3) Set up the database / user  locally
	4) Use roboMongo to visualize data.
	5) Navigate to the /constants folder, and open the config.sample.js file.
	6) Replace the mongoURI with your own, success!
	7) Rename config.sample.js file to EXACTLY config-dev.js


### Localtunnel
For testing webhooks locally, this application uses (https://github.com/localtunnel/localtunnel)[https://github.com/localtunnel/localtunnel]

1) change within parent folder `package.json` `webhook` script.
2) any random characters will do for the postfix of `-s or --subdomain`.
3) copy the `subdomain` into the `subdomain property` within line 2 of `sendgrid_webhook.js` to ensure no enable bug catching in case of crashes.

## API Keys

(to split documentation into a wiki later, adding API key docs)

### Google API
For the google oauth API, create your API key from the API console here: https://console.developers.google

	1) Search for the google+ API
	2) Create oauth credentials
	3) Allow the following authorized JS origins for development:
		- Localhost:5000
		- Localhost:3000
	4) Allow authorized URIs:
		- http://localhost:5000/auth/google/callback
		- http://localhost:3000/auth/google/callback
	5) Navigate to the /constants folder, open the config.sample.js file.
	6) Replace the clientID and clientSecret with your own keys.
	7) Rename config.sample.js file to EXACTLY config-dev.js

### Stripe API
For the stripe API, you will need to create your own account within stripe here: https://stripe.com/ca

        1) Once within the dashboard, click on the developers tab.
        2) Copy the publishable key and secret key into the correct locations (to be updated)
        3) Navigate to the /constants folder, open the config.sample.js file.
	4) Replace the clientID and clientSecret with your own keys.
	5) Rename config.sample.js file to EXACTLY config-dev.js
        6) Navigate to the client directory.
        7) Create a .env.development and .env.production files.
        8) Create an environmental variable called REACT_APP_STRIPE_KEY
        9) add the publishable stripe key to it for both production and development files.
        9) Enjoy!

### Sendgrid Setup
Create your account within: https://app.sendgrid.com/

1) Navigate to Settings > API Keys
2) Copy the API Key within constants/config-dev for development and constants/config-prod for production
3) Navigate to Settings > Mail Settings > Event Notifications.
4) Copy the full localtunnel `full URL` (can be found within the console runtime log) for development and production server URL with the extension `/api/jobs/webhooks` to track mail stats. 

#### API Key

## External services
