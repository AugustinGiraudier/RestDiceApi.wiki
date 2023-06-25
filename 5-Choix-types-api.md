# API REST

L'API REST correspond au type d'api le plus utilisé et le plus connu de tous.
Son point fort principal est le caractère universel de son fonctionnement, 
avec des constructions d'URL standardisées.

Nous avons donc implémenté cette api pour créer une porte universelle vers nos données.

# API GRPC

Pour notre second type d'APi, nous avons choisi d'implementer une API de type GRPC.

Son fonctionnement est plus spécifique, mais son avantage reside dans sa rapidité dans la transmission des donnnées.

En effet, en imaginant que la base de donnée ait à gérer des quantités importantes de data, l'utilisation d'HTTP/2 et la transmission binaire 
d'informations permettrait de gagner énormément en rapidité.

[<-- Retour au Home](Home)