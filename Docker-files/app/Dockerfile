FROM maven:3.9.9-eclipse-temurin-21-jammy AS BUILD_IMAGE

# maven image doesn't have git
RUN apt-get update && apt-get install -y git && rm -rf /var/lib/apt/lists/*

# clone repo
RUN git clone https://github.com/hkhcoder/vprofile-project.git

# build
WORKDIR /vprofile-project
RUN git checkout containers && mvn clean package -DskipTests


FROM tomcat:10-jdk21

LABEL "Project"="Vprofile"
LABEL "Author"="Nitish"

# remove default apps
RUN rm -rf /usr/local/tomcat/webapps/*

# copy your WAR
COPY --from=BUILD_IMAGE /vprofile-project/target/vprofile-v2.war /usr/local/tomcat/webapps/ROOT.war

EXPOSE 8080
CMD ["catalina.sh", "run"]
