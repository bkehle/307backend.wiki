Install maven if you haven't already.

Run these commands from the `adbackend` folder.

Build the server jar:
`mvn package`

Run the server: 
`java -jar ./target/adbackend-0.0.1-SNAPSHOT.jar`

Changing the server port
---
The server runs on port 8080 by default.

If you need to change it, read this: https://stackoverflow.com/questions/21083170/how-to-configure-port-for-a-spring-boot-application

Troubleshooting
---
If you're on Windows, don't run the server through WSL or else Android emulators won't be able to connect.