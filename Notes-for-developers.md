## Add fields to SQL database

0. Locate the appropriate class in `dhis-2/dhis-api/src/main/java/org/hisp/dhis` and add the option (private variable + getter + setter), check any of the existing options for more details on the implementation.

0. Locate the hibernate file (`dhis-2/dhis-services/dhis-service-core/src/main/resources/org/hisp/dhis/chart/hibernate/*`) for this class and add the new property.

0. Edit [TableAlteror.java](https://github.com/EyeSeeTea/dhis2/blob/master/dhis-2/dhis-services/dhis-service-core/src/main/java/org/hisp/dhis/startup/TableAlteror.java) to set a default value for new property.

It's not necessary to create migration SQL scripts, once the server is reloaded, hibernate will see the new property, add it to the DB and run the TableAlteror code to set it to a sane default value for existing records.

## How to easily develop a webapp included in dhis-2

Re-building the entire tree to see a change on the JS webapp would be too cumbersome. Instead, you can develop directly in the target directory that the WAR is using. Let's see an example with dhis-web-visualizer. The original code is located here:

eyeseetea/dhis2eyeseetea/dhis2/dhis-2/dhis-web/dhis-web-apps/src/main/webapp/dhis-web-visualizer

And the target code, here:

eyeseetea/dhis2eyeseetea/dhis2/dhis-2/dhis-web/dhis-web-portal/target/dhis/dhis-web-visualizer

You'll see that any change you do here is visible when you reload the webapp.

Now, to keep track of the changes, go to this target directory (after building and once the war is running) and initialise a temporal GIT repository:

```
git init && git add . && git commit -m "original"
``` 

Now write all you changes you need and create a patch to apply to the source code.

```
$ cd eyeseetea/dhis2eyeseetea/dhis2/dhis-2/dhis-web/dhis-web-portal/target/dhis/dhis-web-visualizer
$ git diff > /tmp/mypath.diff
$ cd eyeseetea/dhis2eyeseetea/dhis2/dhis-2/dhis-web/dhis-web-apps/src/main/webapp/dhis-web-visualizer
$ patch -p1 < /tmp/mypath.diff
# add and commit
```

## Working with separate webapps

A major change from 2.22 to 2.23 was the modularization of several webapps, which now have their own repository. Follow those steps to complete the setup.

### Configure CORS

Webapps on development run on their own server and connect to http://localhost:8080. For that to work, you must enable CORS in the DHIS2 server:

0. Apps -> Settings
0. Access
0. CORS whitelist: Add *http://localhost:8081*

### Setup of *web-pivot*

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

### Setup of *dhis2-gis*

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