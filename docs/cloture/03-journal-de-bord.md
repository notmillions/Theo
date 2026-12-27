# Theo · Journal de bord et procédure de reprise

## Chronologie et provenance

- Rapport de L3 SPI · Le document de 12 pages présente la conception de la partie application, les capteurs, le travail collaboratif et les améliorations futures. Les sections 11 à 13 donnent les précautions, les perspectives et la conclusion.
- GitHub · [0f4c8736](https://github.com/notmillions/Theo/commit/0f4c8736) ajoute le guide, [8c72859d](https://github.com/notmillions/Theo/commit/8c72859d) référence les dépendances et [726d6e17](https://github.com/notmillions/Theo/commit/726d6e17) résume l’application.
- Registre 32 · Le jalon de novembre est déclaré livré. La synthèse Codex du 18 décembre demande de distinguer la reprise en simulation du pilotage réel.

## Démarrage de référence proposé

Dans une copie isolée de la révision retenue, ouvrir drone_app. Préparer Flutter stable, Dart compatible avec ^3.10.4 et le SDK Android. Laisser le drone hors tension. Conserver le verrou pubspec.lock et noter toute modification des dépendances.

1. Lancer flutter doctor et noter les versions et les composants manquants.
2. Lancer flutter pub get puis flutter analyze. Conserver les diagnostics.
3. Exécuter flutter test test/widget_test.dart. Relever les assertions sur le titre Drone Control et les deux boutons décrits dans le post-mortem.
4. Sur émulateur Android, vérifier si l’interface démarre sans liaison. Conserver une capture de l’état initial et toute erreur de plugin Bluetooth.
5. Pour une simulation complète, identifier ou préparer un flux fictif de télémétrie. Relever l’heure de la dernière donnée et la réaction à une coupure. Consigner ce qui a effectivement été observé.

## Fiche de résultat

| Preuve | État de la revue |
|---|---|
| Test Flutter | Fichier identifié sur GitHub, exécution à confirmer |
| Installation vierge et simulation | À rejouer |
| Communication physique et vol | Qualification à documenter séparément |


M09 rapproche les sources. M10 prépare la reprise. M11 conserve les pièces. M12 suit les contrôles. M15 limite la décision au jalon logiciel et documentaire.
