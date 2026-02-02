FROM eclipse-temurin:17-jre
WORKDIR /app
COPY target/DockerTryPro-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8080
# java jar app.jar : this how we start our java apllication
ENTRYPOINT ["java", "-jar", "app.jar"]
