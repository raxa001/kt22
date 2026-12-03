FROM eclipse-temurin:17-jdk-alpine
WORKDIR /app
COPY Main.java .
RUN javac Main.java
EXPOSE 8083
ENTRYPOINT ["java", "Main"]
