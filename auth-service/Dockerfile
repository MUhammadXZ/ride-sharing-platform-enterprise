# auth-service/Dockerfile
FROM eclipse-temurin:17-jre-jammy

ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} app.jar

# JVM tuning for containerized environments, small heap by default
ENV JAVA_OPTS="-Xms256m -Xmx512m -XX:MaxRAMPercentage=70.0"

ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar /app.jar"]
