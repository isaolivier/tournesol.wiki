Welcome to the tournesol wiki!

Les liens :
 - Maquettes :  
https://mockflow.com/app/#Wireframe  
https://ninjamock.com/s/Z1V74  

 - Build Travis : https://travis-ci.org/isaolivier/tournesol

Démarrage de l'application avec springboot.

## Consulter les données de la base en mémoire

Accès à la console h2 : http://localhost:8081/h2-console/  

Au premier accès à la console, un login mot de passe est demandé : user / [mot de passe affiché dans la console]  

Url de la base : jdbc:h2:mem:testdb  
Login : sa  
Password :  

Les données contenues dans cette base sont issues du fichier tournesol-back/src/main/resources/import.sql

## Consulter swagger

http://localhost:8081/swagger-ui.html