FROM eclipse-temurin:25-jdk-jammy AS build
WORKDIR /opt/app
COPY . .
RUN ./gradlew :2024-purchase-transactions:clean :2024-purchase-transactions:bootJar --no-daemon

FROM eclipse-temurin:25-jre-jammy
RUN mkdir /opt/app
COPY --from=build /opt/app/2024-purchase-transactions/build/libs/2024-purchase-transactions-*.jar /opt/app/purchase-app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/opt/app/purchase-app.jar"]
