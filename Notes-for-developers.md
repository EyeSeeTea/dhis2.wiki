## Running tests for the whole package

```
$ cd dhis-2
$ mvn test
$ mvn test -f dhis-api/pom.xml
$ mvn test -f dhis-services/pom.xml
$ mvn test -f dhis-support/pom.xml
$ mvn test -f dhis-web/pom.xml
```

## Adding fields to SQL database

* Locate the appropriate class in `dhis-2/dhis-api/src/main/java/org/hisp/dhis` and add the option(s) (a private variable + getter + setter). Check any of the existing options for more details on the implementation, it should be pretty straightforward.

* Locate the hibernate .hbm.xml file (`dhis-2/dhis-services/dhis-service-core/src/main/resources/org/hisp/dhis/chart/hibernate`) for the class and add the new property.

* Add to [TableAlteror.java](https://github.com/EyeSeeTea/dhis2/blob/master/dhis-2/dhis-services/dhis-service-core/src/main/java/org/hisp/dhis/startup/TableAlteror.java) the default value for new property. You need this step to avoid `NULL` values for the existing rows, you will probably get an error hibernate otherwise.

It's not necessary to create migration SQL scripts: once the server is reloaded, hibernate will see the new property, add it to the DB and run the TableAlteror code to set it to a sane default value for existing records.

## Use a custom webapp

* Clone the dhis repository to your user. For example: https://github.com/dhis2/dhis2-pivot -> https://github.com/EyeSeeTea/dhis2-pivot.
* Edit `.gitmodules` and set the forked repository:

```
[submodule "webapps/dhis-web-pivot"]
    path = webapps/dhis-web-pivot
    url = https://github.com/EyeSeeTea/dhis2-pivot
```

* `git submodule sync`

* You have to use a different version in the `pom.xml` of your webapp:

```
--- webapps/dhis-web-pivot/pom.xml
+++ webapps/dhis-web-pivot/pom.xml
@@ -6,7 +6,7 @@
 
   <groupId>org.hisp.dhis</groupId>
   <artifactId>dhis-app-pivot</artifactId>
-  <version>2.23-SNAPSHOT</version>
+  <version>2.23-SNAPSHOT-EYESEETEA</version>
```

When the modifications are finished, build the final package like this:

```
$ npm run build
$ mvn install install:install-file -DgroupId=org.hisp.dhis -DartifactId=dhis-app-pivot -Dversion=2.23-SNAPSHOT-EYESEETEA -Dpackaging=jar -Dfile=target/dhis-app-pivot-2.23-SNAPSHOT-EYESEETEA.jar
```

* And finally instruct the dhis main app to use this new version of the package:

```
--- dhis-2/dhis-web/dhis-web-apps/pom.xml
+++ dhis-2/dhis-web/dhis-web-apps/pom.xml
@@ -64 +64 @@
-                  <version>${apps.version}</version>
+                  <version>${apps.version}-EYESEETEA</version>
diff --git webapps/dhis-web-pivot webapps/dhis-web-pivot
```
## How to easily develop a webapp included in dhis-2

Re-building the entire tree to see a change on the JS webapp would be too cumbersome. Instead, you can develop directly in the target directory that the WAR is using. Let's see an example with dhis-web-visualizer. The original code is located here:

dhis2/dhis-2/dhis-web/dhis-web-apps/src/main/webapp/dhis-web-visualizer

And the target code, here:

dhis2/dhis-2/dhis-web/dhis-web-portal/target/dhis/dhis-web-visualizer

You'll see that any change you do here is visible when you reload the webapp.

Now, to keep track of the changes, go to this target directory (after building and once the war is running) and initialise a temporal GIT repository:

```
git init && git add . && git commit -m "original"
``` 

Now write all you changes you need and create a patch to apply to the source code.

```
$ cd dhis2/dhis-2/dhis-web/dhis-web-portal/target/dhis/dhis-web-visualizer
$ git diff > /tmp/mypath.diff
$ cd dhis2/dhis-2/dhis-web/dhis-web-apps/src/main/webapp/dhis-web-visualizer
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

And then you should see the app at `localhost:8081`. Note that changes on *dhis-web-pivot* will be applied at the moment. Changes on *d2-analysis*, however, requires rebuilding *d2-analysis* and restarting the *web-pivot* server (maybe there is a workaround, I haven't found it at this moment). *d2-analysis* is a dependency of the *web-pivot* module, any update on it do not refresh the whole module. *d2-analysis* contains a set of tools, it meant to be an independent project although at the moment are quite dependent to the pivot and chart modules.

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

## Dashboard & webapps

After you have made a change in any webapp (internal or external), always make sure it also works then it's used as a widget in a dashboard (web-pivot, charts, etc). Sometimes the functionally is well modularized, but in some packages you need to replicate the changes to some (usually almost identical) Javascript files.

## The attribute-combo-option task

See https://github.com/EyeSeeTea/dhis2/commit/bab6146e for a full diff of the changes applied. This commit contains as well the only tests develop for this project.

There were two ways of implementing this feature: 

1. create a new operand that had those 3 fields
2. reuse the class `DataElementOperand.java` (which encapsulates element/category-option-combo) adding this new field (`attributeOptionCombo`). 

For simplicity we have taken the second option.

Perhaps on the most cryptic additions to the code is the grouped (operandsGroupedByAttributePresence) performed here:

https://github.com/EyeSeeTea/dhis2/blob/92aa59dae18a04f02203caf2b757b6fbbc7f9985/dhis-2/dhis-services/dhis-service-analytics/src/main/java/org/hisp/dhis/analytics/data/DefaultAnalyticsService.java

The reason is that the query performed must be homogeneous. Either it has only category-option-combo or it has both category-option-combo and attribute-option-combo. Otherwise the query planner will raise an error complianing about null values.