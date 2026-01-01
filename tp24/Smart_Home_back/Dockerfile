# Dockerfile modifié pour le backend Spring Boot
# Utilise une image Java officielle
FROM openjdk:17-jdk-slim

# Ajout du jar de l'application
COPY target/app.jar.original app.jar

# Expose le port 8080
EXPOSE 8080

# Commande de lancement
ENTRYPOINT ["java", "-jar", "app.jar"]
# Fin du Dockerfile
