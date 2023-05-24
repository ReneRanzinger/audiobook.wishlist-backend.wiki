H2 is a in-memory database that is useful for developing and testing. The state of the database is lost during redeployment and must be recreated with each start.

## Adding H2 database
To add the database to the project the following dependency needs to be added to the [pom.file](../blob/main/pom.xml):
```
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
        </dependency>
```

## Accessing database
At the following lines to the [application.properties](../blob/main/src/main/resources/application.properties) file:
```
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
```
The first line will enable the web console that allows to access the database. The second line defines the URL for the web console. Say your server port is 8080 this configuration will allow you to access the web console under `http://localhost:8080/h2-console/`. The upcoming form will allow to connect to the database.

![Screenshot_20230523_233630](https://github.com/ReneRanzinger/audiobook.wishlist-backend/assets/2267640/cb6deb53-f344-4f9b-8054-60d104ca999d)

You will need to adjust the JDBC URL. If you did not do any further configuration (see below) the database will be auto create with a random name. In the Spring console log for a line like this:
```
[mo.s.b.a.h2.H2ConsoleAutoConfiguration : H2 console available at '/h2-console'. Database available at 'jdbc:h2:mem:d4e7cc8b-66e4-4e3a-81e3-9fe4e8009761'
```

## Advanced configuration
In addition to the default configuration to access the database it is also possible to fix the database name, set a user name and password in the [application.properties](../blob/main/src/main/resources/application.properties).
```
spring.datasource.url=jdbc:h2:mem:myDB
spring.datasource.username=sa
spring.datasource.password=
spring.datasource.driver-class-name=org.h2.Driver
```
This example creates a in memory database with the name *myDB* uses the default user *sa* with no password.

## File based H2 database
It is also possible to use the H2 database as a file based database. For this purpose change the URL in the advanced configuration of the [application.properties](../blob/main/src/main/resources/application.properties):
```
spring.datasource.url=jdbc:h2:file:~/test.db
```
to create a file *test.db* in the Linux home directory. In this case tables are not created by default so generate DDL needs to be enabled:
```
spring.jpa.generate-ddl=true
spring.jpa.hibernate.ddl-auto=create
```
The first line enables generate DDL. The second line defines that table will be only created. If the database should be wiped after the run use `create-drop`.