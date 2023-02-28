# Ajouter un ouvrage
## Spécification
### R&cit utilisateur
###  Critéres d'acceptation
1. les auteur sont affiches dans une liste déroulante (dans un 1er temps)
1. je peux saisir le titre de l'ouvrage dans une zone de saisie
1. je dois valider
1. un message " votre ajouts a bien eté pris en compte "
1. Un clic sur un lien affiche la liste des ouvrages de l'auteur

## Diagramme de sequence
![newOuvrageSequence](https://user-images.githubusercontent.com/104059075/221835548-f6546141-9a95-484e-9938-ddf011930b8e.png)

<pre>
@startuml
participant Navigateur
participant Vue

== formulaire ==
Navigateur -> Controleur: GET /?action=ajouteOuvrage
Controleur -> Vue: newOuvrageV.php
Vue --> Navigateur: formulaire
== action ==
Navigateur -> Controleur: POST /?action=ajouteOuvrage\navec titre
Controleur -> Controleur: $newTitre = le titre de l'ouvrage
Controleur -> Dao: OuvrageDAO::newOuvrage($newTitre)
Dao -> SGBD: INSERT ...
SGBD --> Dao: lignes ou erreur
Dao --> Controleur: $nb de ligne affectees
Controleur -> Vue: newOuvrageV.php
Vue --> Navigateur: message
</pre>