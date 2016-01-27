Welcome to the carto-emploi wiki!

## Recherche par métiers
La liste des intitulés pour un code rome, par exemple M1805 est assez longue https://candidat.pole-emploi.fr/candidat/rechercheoffres/avancee/selectionappellation/A__DEPARTEMENT_75___P__________INDIFFERENT_________________M1805______



# Pistes d'amélioration du projet : 

## Nombre d'offres d'emploi : 

Pole emploi parser only crawl page 1


## Mise à jour de la base de donnée

Il est possible de manipuler postgres directement sur Heroku avec pg admin ou en SSH.
Donc, on peut alimenter la base heroku directement via nos terminaux en lançant les scripts du parser.
Par contre, comme y'a des soucis de connexion à la base de donnée (voir issue #25) dont j'ignore l'origine, je garde dans un coin qu'on peut faire des exports de la base locale vers celle sur heroku.

Voir la doc

    https://devcenter.heroku.com/articles/heroku-postgres-import-export
    http://www.postgresql.org/docs/9.1/interactive/backup-dump.html



## Requêtes

* Utiliser QuotaGuard pour contrer le problème de limitations des requêtes envoyées à Geocoder 

## Source de données

Les données Pole Emploi sont désormais accessibles via http://www.emploi-store-dev.fr/portail-developpeur/donneesdoctechnique;jsessionid=C1iCvp_4lTnhIMhqjbKAgu-aJbCluBVwbp7T3L4aqVlJB15KJfX-!-1026474708#
ou également sur le site Open Data : https://www.data.gouv.fr/fr/organizations/pole-emploi/#datasets