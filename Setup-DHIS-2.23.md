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

And start the server:

```
$ cd dhis-web/dhis-web-portal
$ DHIS2_HOME=/path/to/directory/containing_dhis.conf/ mvn jetty:run-war
```

And now go to your browser: `http://localhost:8080`.