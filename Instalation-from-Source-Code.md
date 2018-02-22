Welcome to the Zuul wiki!

# Instalation from Source Code

- Clone dependencies https://github.com/utec/base-zuul.git
- Execute : **mvn clean install** from commandline
- Clone web and data projects https://github.com/utec/Application-Configuration-Management.git
- Copy this file
  - From zuul-web/src/main/resources/examples/zuul-data-config.properties to zuul-web/src/main/resources/zuul-data-config.properties
- For demo purposes modify this file zuul-web/src/main/webapp/WEB-INF/web.xml  19 line :
  - From <param-value>security-openid</param-value> to <param-value>security-**demo**</param-value>
  
- Finally execute : **mvn clean install** from commandline. This will generate a war fie called : zuul-web/target/zuul-web-1.3-SNAPSHOT.war
- Copy this war to webapps tomcat folder. You could rename from zuul-web-1.3-SNAPSHOT.war to zull.war  to make it simple.
- Open your favorite browser pointing at http:localhost:8080/zull
- Click in login and enter this crendentials :
  - user : admin
  - password : demo
- Happy properties management.