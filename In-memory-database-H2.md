H2 is a in-memory database that is useful for developing and testing. The state of the database is lost during redeployment and must be recreated with each start.

## Adding database
To add the database to the project the following dependency needs to be added to the [pom.file](../blob/main/pom.xml):
```
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
        </dependency>
```
