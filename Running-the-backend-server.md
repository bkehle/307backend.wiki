Install maven if you haven't already.

Run these commands from the `adbackend` folder.

Build the server jar:
`mvn package`

Run the server: 
`java -jar ./target/adbackend-0.0.1-SNAPSHOT.jar`

Changing the server port
---
The server runs on port 8080 by default.

Read this on how to change it: https://stackoverflow.com/questions/21083170/how-to-configure-port-for-a-spring-boot-application