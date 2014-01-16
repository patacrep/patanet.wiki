# État du projet

Cette page récapitule ce qui fonctionne, est en cours d'implémentation ou est à implémenter pour le projet songbook-web. 

## Fonctionne
Pas grand chose pour le moment.

* La zone d'administration (http://server.loc/admin/ : admin, admin)
* L'affichage des chants à l'adresse (http://server.loc/chants/auteur/chant/)
* Gestion des utilisateurs : login, logout, changer de mdp et recover mdp.

## Sont en cours d'implémentation
* Le stockage des fichiers *.sg et *.sb dans un dépot git. Il reste à :
    * Charger les fichiers pour l'affichage
    * Sauver les fichiers après l'édition/ajout via un formulaire web
    * Interagir avec git : pull, commit et push

## Proposition de feuille de route
1. Gestion des utilisateurs (register/login/recover mdp) et des rôles (visiteur, utilisateur, modérateur, admin)
2. Gestion des recueils (*.sb) et compilation en pdf
3. Mise en bdd des artistes + titres pour implémenter une recherche
4. Ajout / modification des chants (*.sg)
5. Suivis des changements des chants (avec git commit / pull)

### Autres developpements
* personnaliser les options de compilation (page d'accueil, orientation format, index)
* rechercher parmi les paroles
* visualisation en ligne des chants avec les accords (transformation du .sb en html)
* gestion des droits d'accès et des partages
* section dans les recueils
* ...