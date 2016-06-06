# Compile

See https://www.dhis2.org/development for a full explanation, but this should work:

```
$ cd dhis2/dhis-2
$ mvn clean install -DskipTests=true
$ cd dhis-web
$ mvn clean install -DskipTests=true
```

# Run

Create your `dhis.conf`, for example:

```
# Hibernate SQL dialect
connection.dialect = org.hibernate.dialect.PostgreSQLDialect

# JDBC driver class
connection.driver_class = org.postgresql.Driver

# JDBC driver connection URL
connection.url = jdbc:postgresql:dhis2

# Database username
connection.username = dhis

# Database password
connection.password =

# Database schema behavior, can be validate, update, create, create-drop
connection.schema = update

# Encryption password (sensitive)
#encryption.password = xxxx
```

To start the server (port 8080):

```
$ cd dhis-web/dhis-web-portal
$ DHIS2_HOME=/path/to/directory/containing/dhis.conf/ mvn jetty:run-war
```

# Working with webapps

A major change from 2.22 to 2.23 was the modularization of several webapps, which now have their own repository. Follow those steps to complete the setup.

## Configure CORS

Webapps on development run on their own server and connect to http://localhost:8080. For that to work, you must enable CORS in the DHIS2 server:

0. Apps -> Settings
0. Access
0. CORS whitelist: Add *http://localhost:8081*

## Setup of *web-pivot*

The webapp *web-pivot* depends on *d2-analysis* and the released npm package might not be (at this moment it's not) synced with the code in github. So we need to instruct *npm* to use the local *d2-analysis*:

```
$ git clone https://github.com/EyeSeeTea/dhis2
$ cd dhis2
$ git submodule update
$ cd webapps/dhis-d2-analysis
$ npm install
$ sudo npm link
$ cd ../dhis-web-pivot
$ npm install
$ rm -rf node_modules/d2-analysis
$ sudo npm link d2-analysis
$ cd ../dhis-d2-analysis 
$ sudo npm run build
$ cd ../dhis-web-pivot
$ npm start
```

And then you should see the app at `localhost:8081`. Note that changes on *dhis-web-pivot* will be applied at the moment. Changes on *d2-analysis*, however, requires rebuilding *d2-analysis* and restarting the *web-pivot* server (maybe there is a workaround, I haven't found it at this moment).

## Setup of *dhis2-gis*

Similarly to *web-pivot* this module may require the latest github version of *dhis2-gis-api* to work, so we'll need to create a link:

```
$ git clone https://github.com/EyeSeeTea/dhis2
$ cd dhis2
$ git submodule update
$ cd webapps/dhis2-gis-api
$ npm install
$ sudo npm link
$ cd ../dhis2-gis
$ # edit webpack-base-config.js if necessary, see note below.
$ npm install
$ rm -rf node_modules/dhs2-gis-api
$ sudo npm link dhis2-gis-api
$ cd ../dhis2-gis-api 
$ sudo npm run build
$ cd ../dhis2-gis
$ npm start
$ Go to localhost:8081
```

Notes: 

0. I had to edit `dhsi2-gis/webpack-base-config.js` to change a hardcoded path that was left by the developers (inadvertently, I guess): `path.resolve('/Users/bjornadm/Sites/dhis2-gis-api/src/')` -> `path.resolve('../dhis2-gis-api/src')`. Issue: https://github.com/dhis2/dhis2-gis/issues/112

0. If you have to work with many webapps at the same time you can change locally the server port (see file `webpack.config.js`).