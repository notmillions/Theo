# Theo · Post-mortem du jalon logiciel

## Retour sur le cadrage

Le registre demande de vérifier Docker. Le fil ChatGPT de novembre demandait notamment comment documenter les prérequis. Le guide précise que Flutter utilise le SDK Android et que la communication HC-06 dépend du téléphone. Docker peut isoler des outils de développement. La procédure fournie repose sur Flutter et le SDK natif. Le fichier requirements.txt sert d’inventaire.

## Cinq pourquoi sur la preuve de fonctionnement

1. Pourquoi le niveau de validation reste-t-il incertain ? Le rapport décrit le travail réalisé sans fournir de journal de vol associé au commit examiné.
2. Pourquoi examiner le test du dépôt ? Il précise ce que l’on peut vérifier automatiquement.
3. Que vérifie-t-il ? La présence du titre et des libellés d’armement et d’atterrissage automatique.
4. Où se situe l’écart ? Un libellé peut rester visible après une perte de connexion. Il faut observer le comportement de la session et la provenance des données.
5. Quel livrable rendrait le résultat réutilisable ? Un scénario hors matériel horodaté, une capture et un relevé de l’état attendu puis observé.

## AMDEC

| Risque | Effet | Contrôle proposé |
|---|---|---|
| Armement automatique au démarrage signalé dans le README | Mouvement inattendu des moteurs | Maintenir la reprise documentaire hors tension et faire examiner le mécanisme de sécurité avant essai matériel |
| Donnée ancienne encore visible | Interprétation erronée de l’état courant | Interrompre la source simulée et vérifier le marquage de la dernière mesure |
| Valeur fictive mal identifiée | Démonstration confondue avec un relevé réel | Afficher un indicateur de simulation sur chaque capture |
| Dépendance Bluetooth indisponible | Démo bloquée sur ordinateur | Contrôler le rendu du widget indépendamment du périphérique |

## Leçon de reprise

Associer à chaque fonctionnalité la preuve correspondant à son niveau. Une capture atteste l’affichage. Une trace de session documente un échange. Un essai réel demande un compte rendu propre à sa configuration. Conserver ces trois catégories dans le journal évite d’étendre une conclusion au-delà des contrôles réalisés.

M02 critique la portée des tests. M06 et M07 dégagent une pratique de preuve graduée. M13 simule une déconnexion. M16 suit ses effets sur l’utilisateur.
