# Lister mes emprunts
## Récit utilisateur
En tant qu'abonné<br/>
Je peux gérer mes emprunts<br/>
Pour savoir où j'en suis, et prolonger mes emprunts sans me déplacer.

### Critères d'acceptation
1. Je dois être connecté (en tant qu'abonné)
1. Chaque ligne affiche le titre de l'ouvrage, le prénom/nom de l'auteur, le nom de la bibliothèque d'emprunt, et la date de retour prévue
1. Si je n'ai pas prolongé 2 fois ou plus un ouvrage, sa ligne affiche un bouton "Prolonger"
1. Un clic sur "Prolonger" me demande confirmation
1. Si je confirme, la date de retour est décalée du délai de prêt

## Diagramme de séquence
![image](https://user-images.githubusercontent.com/103112465/220300254-b4b9398d-bd93-4e01-b0e7-ad0f916e22e0.png)
 ### code plantuml
<pre>
@startuml
participant Navigateur
participant Vue

Navigateur -> Controleur: GET /mesEmprunts
Controleur -> Controleur: récupère lu user en session
Controleur -> Controleur: user est null ?
Controleur -> Dao: EmpruntDao.\ngetByIdAbonne(userId)
Dao -> SGBD: SELECT ...
SGBD --> Dao: lignes ou erreur
Dao --> Controleur: array de lignes $emprunts
Controleur -> Vue: mesEmpruntsV.php
Vue --> Navigateur: tableau html\ndes emprunts
@enduml
</pre>