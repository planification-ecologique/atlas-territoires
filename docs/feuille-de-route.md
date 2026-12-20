# Feuille de route

## Fait (prototype)

- Registre des indicateurs et des paires en YAML, validé par `python -m atlas_pipeline check`.
- Pipeline H3 r8 pour les 13 régions de métropole, avec quatre familles de méthodes d'agrégation et des tests.
- Application statique en français : sélecteur de région, paires classées, composition libre, indicateurs,
  infobulles, recherche de commune.
- Données réelles des 13 régions de métropole, avec des URL et des colonnes vérifiées (novembre 2026).
- Fichiers de données en JSON (tableaux encodés en base64), lisibles derrière les proxys des postes
  de l'administration.
- Jeu de démonstration synthétique, régénérable avec `python -m atlas_pipeline demo`.

## Prochaines étapes

1. **Relire les seuils** "élevé" et "faible" avec des experts métier (DGALN, Cerema, DREAL) : ce sont eux qui
   déterminent les surfaces affichées.
2. **Couches propres à la France** qui font la valeur ajoutée : zonage des PLU (zones AU), friches
   (Cartofriches), retrait-gonflement des argiles, recul du trait de côte, zones d'accélération des EnR,
   projections TRACC (DRIAS), tension sur la ressource en eau.
3. **Agrégation par territoire** : EPCI, SCoT (pour le ZAN), départements, avec un tableau des paires par
   territoire.
4. **Rendu à plus grande échelle** : les 13 régions sont déjà construites et consultables une par une
   (environ 794 000 hexagones r8 au total). Restent le rendu WebGL H3, le chargement de r9 par fenêtre, et
   l'index commune en int32 (déjà en place).
5. **Hébergement et gouvernance** : l'application est déployée sur GitHub Pages à chaque push sur `main`.
   Restent le choix d'un hébergement durable, qui maintient les données et à quel rythme.
6. **Contact avec l'auteur de land.toekom.st** (Ganesh Babu) pour comparer les méthodes de seuils et
   d'explication des indicateurs.
7. **DROM** : le registre ne couvre pour l'instant que la métropole.
