# Theo · Vision 2026 · Projet 32

**Clôturé · Jalon logiciel et documentaire livré.** La simulation et la qualification en vol restent à confirmer séparément.

**Novembre · Drone · P1 · Jalon logiciel et documentaire livré.** La révision de référence est [726d6e17](https://github.com/notmillions/Theo/commit/726d6e17). Le registre demande une installation propre et une démonstration en simulation. La qualification en vol reste ouverte.

[Post-mortem](02-post-mortem.md) · [Journal et procédure de reprise](03-journal-de-bord.md)

## Plan global et cahier des charges

Le projet universitaire de L3 SPI réunit une application mobile et un contrôleur embarqué. Un utilisateur doit pouvoir connaître l’état de la connexion et interpréter les données du drone. Pour la reprise pédagogique, un étudiant doit pouvoir présenter l’interface et expliquer la boucle de contrôle depuis un poste indépendant du drone.

| Besoin | Composant documenté | Critère de recette proposé |
|---|---|---|
| Ouvrir le tableau de commande | Application Flutter en Dart | Le titre et les commandes principales sont lisibles sur un écran Android |
| Comprendre la connexion | Bluetooth série classique HC-06, profil SPP | L’interface signale une liaison indisponible et conserve un état explicite |
| Suivre le système | Terminal de diagnostic et télémétrie | Une mesure affiche sa provenance et son ancienneté |
| Expliquer le comportement | Arduino en C++, centrale inertielle MPU6050 et GPS | Relier la mesure, son traitement et la nouvelle observation dans le schéma du rapport |

## Architecture et portée

Le téléphone fournit l’interface. La liaison série transporte les échanges avec le contrôleur. Arduino assure le traitement embarqué. Le rapport place le PID complet, la fusion avancée des capteurs et la carte GPS parmi les perspectives. La présence de composants associés dans le dépôt appelle une vérification fonctionnelle par version.

## Sprints proposés pour la reprise

1. Reconstituer la révision dans une copie propre, relever les versions de Flutter et Dart et conserver le résultat de l’analyse statique.
2. Préparer une démonstration hors matériel avec une source fictive explicitement marquée. Montrer une donnée reçue, une interruption et le retour à l’état déconnecté.
3. Associer une capture, la révision et les limites à la fiche de démonstration. Traiter la sécurité de l’armement dans une revue distincte avant tout branchement.

M01 clarifie le besoin de démonstration. M04 adopte le rôle de l’étudiant. M03 et M08 retracent la chaîne de mesure. M05 et M14 donnent priorité à une reprise hors matériel.
