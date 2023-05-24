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
At the following lines to the application.properties file:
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

