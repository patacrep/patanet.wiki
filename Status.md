# État du projet

Cette page récapitule ce qui fonctionne, est en cours d'implémentation ou est à implémenter pour le projet songbook-web. 

## Fonctionne

* La zone d'administration (http://server.loc/admin/ : admin, admin)
* L'affichage des chants à l'adresse (http://server.loc/chants/auteur/chant/)
* L'affichage de listes de chants par auteurs et de liste d'auteurs
* Gestion des utilisateurs : login, logout, changer de mdp, recover mdp et inscription.
* Import des chants existant, avec mise en bdd des artistes + titres (voir [#7](../issues/7))
* Gestion des utilisateurs (register/login/recover mdp)
* Carnet de chant :
  * création
  * ajout et ré-ordonnancement de chants
  * ajout de sections
* Génération asynchrone du carnet (PDF)
* Gestion des recueils (*.sb) depuis l'application web
* Compilation en pdf 

### À faire pour la prochaine version

* Information de l'utilisateur sur la génération des PDFs [#38](../issues/38)
* Téléchargement du PDF [#39](../issues/39)
* Suppression des PDFs après un certain temps [#40](../issues/40)
* Déploiement
* Tests

### Autres développements ultérieurs
* Gestion des groupes (modérateur, admin) et des permissions (voir [#33](../issues/33))
* Implémenter une recherche
* Ajout / modification des chants (*.sg) depuis l'interface web
* personnaliser les options de compilation (page d'accueil, orientation format, index)
* rechercher parmi les paroles
* visualisation en ligne des chants avec les accords (transformation du .sb en html)
* gestion des droits d'accès et des partages
* section (\songsection) dans les recueils
* Suivis des changements des chants (avec git commit / pull)
* ...