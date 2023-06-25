# Schéma représentant la structure du projet API

<img src="./Screen/ApiGateway.png" alt="Screen2">

Sur cette représentation, on peut voir que l'API gateway permet d'interfacer le microservice REST par rapport aux applications clientes.  

Les clients dialoguent avec la gateway, cette dernière avec les microservices qui vont recuperer ou rpercuter les changements en base.

Notre API Gateway est disponible sur le port 5003 et notre API RESTE sur le port 7125.

[<-- Retour au Home](Home)