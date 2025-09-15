# Fase de construcción (compilación)
FROM eclipse-temurin:24-jdk-alpine as builder
WORKDIR /app
COPY . .
# Instala Maven y compila el proyecto
RUN apk add --no-cache maven && \
    mvn clean package -DskipTests && \
    apk del maven

# Fase final (ejecución)
FROM eclipse-temurin:24-jre-alpine
WORKDIR /app
# Copia solo el JAR compilado desde la fase de construcción
COPY --from=builder /app/target/*.jar app-estudiantes.jar

EXPOSE 8080
CMD ["java", "-jar", "app-estudiantes.jar"]


