# Working with webapps

A major change from 2.22 to 2.23 was the modularization of several webapps, which now have their own repository. Follow those steps to complete the setup.

## Configure CORS

Webapps on development run on their own server and connect to http://localhost:8080. For that to work, you must enable CORS in the DHIS2 server:

0. Apps -> Settings
0. Access
0. CORS whitelist: Add *http://localhost:8081*

## Setup of webapps

An example of how to work with the *web-pivot* which heavily depends on *d2-analysis*. Steps:

```
$ git clone https://github.com/EyeSeeTea/dhis2
$ cd dhis2
$ git submodule update
$ cd webapps/dhis-d2-analysis
$ sudo npm link
$ cd ../dhis-web-pivot
$ rm -rf node_modules/d2-analysis
$ sudo npm link d2-analysis
$ cd ../dhis-d2-analysis 
$ sudo npm run build
$ cd ../dhis-web-pivot
$ npm start
$ Go to localhost:8081
```

Note that changes on *dhis-web-pivot* will be applied at the moment. Changes on *d2-analysis*, however, needs a rebuild of *d2-analysis* and a restart of the server in *web-pivot* (maybe there is a workaround, we haven't found it at this moment).