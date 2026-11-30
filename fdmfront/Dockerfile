FROM maven:3-eclipse-temurin-21 AS build

WORKDIR /app

COPY . .

RUN mvn -B -DskipTests package

FROM tomcat:10.1-jre21-temurin

RUN rm -rf /usr/local/tomcat/webapps/*

COPY --from=build /app/target/fdmfront.war \
    /usr/local/tomcat/webapps/ROOT.war

EXPOSE 8080
