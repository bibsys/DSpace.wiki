## DIAL.pr v1.0.2
* Fix **Mes dépôts**: La pages "mes dépôts" ne listait pas toute les publications après la première connexion (et le link entre la personne est son profil). 
* Fix **FNRS** citations: La citation FNRS des "communication publiées dans un serial" ne donnait aucune indication du serial.
* Fix **not applicable** metadata in edit-mode: Lorsqu'on édite une publication archivée et que le terme "n/a" avait été utilisé lors de l'encodage, le champ était vide. Il fallait donc ré-encoder la valeur "n/a" mais cela générait une nouvelle erreur. Le terme "n/a" est ses dérivés sont maintenant gardé en tant que métadonnées (ils ne sont plus supprimé). Ils ne sont jamais exposés (portail, OAI-PMH, Citation)
* Fix **Bibliography export button**: Les "delegators" peuvent maintenant utiliser le bouton "export bibliography" sur la page de n'importe quel auteur.
* Fix **submission form**: Ajout de plus de souplesse pour l'encodage des ISBN pour un book-part
* Fix **anonymous requestCopy response**: Il est maintenant nécessaire d'être authentifié pour valider une demande de request copy. Cela empêche les demandes de mise en OA de la part de "anonymous" 


## DIAL.pr v1.0.1

* Amélioration de **infrastructure**: Plus robuste et découplée des autres applications.
* Amélioration du **moteur de recherche**: Optimisation des performances et gain de stabilité.
* Limitation du **fulltext indexing**: 50.000 premiers caractères (~40 pages) gain de plus de 30Gb de données sur le moteur de recherche.
* Correction des erreurs de migrations sur le titre des journaux: le matching d'un journal sur base de son titre était trop floue (fuzzy). ~35.000 items corrigés.
* Correction des erreurs de migration sur les dates de conférences: les dates de conférences dans DSpace doivent suivre le format iso "YYYY-MM-DD"; alors que dans l'ancien DIAL c'était un champ libre. ~90.000 corrections de date (~3500 correction manuelle en attente. Jobiste ?)
* Fix **bibliography" file format name**: le fichier téléchargé avait une extension ".pdf;"
* Fix **searchAPI** endpoint: Permettre l'usage de la "," dans l'argument "fq" (ESB, DIAL2Score)
* Add **indexingAPI** endpoint: Permettre/Forcer la réindexation d'une publication à la demande.
* Fix **large authors publication**: les publications ayant plusieurs centaines d'auteurs posait problème car l'extraction automatique depuis les sources externes (Grobe/CrossRef/Arxiv) "polluait le formulaire". L'extraction automatique ne sort maintenant plus que les 20 premiers auteurs et ajoute la mention "et.al" si il y en a plus.
* Fix **Persicops export**: Correction de petites erreurs dans la sortie OAI-PMH au format METS/MODS pour Periscops (FNRS)
* **Handle migration**: Migration des anciens permalien (handle) vers la page ad-hoc sur le nouveau portail.