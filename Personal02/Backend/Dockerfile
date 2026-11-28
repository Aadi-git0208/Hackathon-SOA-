FROM maven:3.9.11-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN printf '<settings><mirrors><mirror><id>gcs</id><mirrorOf>central</mirrorOf><url>https://maven-central.storage-download.googleapis.com/maven2/</url></mirror></mirrors></settings>' > /tmp/settings.xml \
    && for i in 1 2 3 4 5; do mvn -q -s /tmp/settings.xml -DskipTests package && break; echo "retry $i"; sleep 20; done \
    && ls target/*-SNAPSHOT.jar

FROM eclipse-temurin:21-jre-jammy
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/* \
    && groupadd --system app \
    && useradd --system --gid app --no-create-home app
WORKDIR /app
# Copy only the executable fat jar (exclude the .plain.jar produced by Spring Boot Maven plugin)
COPY --from=build /app/target/*-SNAPSHOT.jar /tmp/app-jars/
RUN find /tmp/app-jars -name "*.jar" ! -name "*.plain.jar" -exec cp {} /app/app.jar \; && rm -rf /tmp/app-jars
USER app
ENTRYPOINT ["java", "-jar", "/app/app.jar"]