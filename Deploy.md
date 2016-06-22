# Create war with custom DEV code

By default, the build process of dhis2 will use the JAR packages published. To create a `dhis.war` containing our own modifications, we must use a custom version and modify the `pom.xml` files. An example with `web-pivot`:

0. `webapps/dhis-web-pivot/pom.xml`: Change version to `<version>2.23-SNAPSHOT-EYESEETEA</version>`

0. `dhis-2/dhis-web/dhis-web-apps/pom.xml`: Change version for `dhis-app-pivot` to `<version>${apps.version}-EYESEETEA</version>`

0. Build web-pivot JAR: This will create a JAR file in the `target` directory: `$ npm run build && mvn install`

0. Install the custom JAR to the local maven repository: `$ mvn install:install-file -DgroupId=org.hisp.dhis -DartifactId=dhis-app-pivot -Dversion=2.23-SNAPSHOT-EYESEETEA -Dpackaging=jar -Dfile=target/dhis-app-pivot-2.23-SNAPSHOT-EYESEETEA.jar`

0. Finally, build the *war* file with the usual commands (https://github.com/EyeSeeTea/dhis2/wiki/Setup-DHIS-2.23)