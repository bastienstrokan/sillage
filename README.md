# Sillage — première version

Sillage est une application web progressive (PWA) locale-first pour notes et connaissances.

## Fonctionnalités du prototype
- Notes libres et fiches de connaissances
- Étiquettes
- Références / sources
- Connexions entre fiches (saisies sous forme de titres)
- Recherche plein texte locale
- Révisions simples à répétition espacée
- Export et import JSON
- Cache hors connexion via Service Worker
- Stockage des entrées dans IndexedDB

## Installation sur iPhone
1. Héberge le dossier sur un site HTTPS (par exemple GitHub Pages ou un hébergement personnel).
2. Ouvre l'adresse dans Safari sur l'iPhone.
3. Appuie sur Partager, puis « Sur l'écran d'accueil ».
4. Lance Sillage depuis son icône.

La première visite nécessite une connexion pour charger l'application et son Service Worker. Ensuite, l'interface peut être ouverte hors connexion.

## Important
- Les données sont stockées dans le navigateur de l'appareil. Elles ne sont pas synchronisées.
- Fais régulièrement un export JSON depuis la fonctionnalité de sauvegarde (à ajouter à l'interface de la prochaine itération ; le moteur d'export est déjà présent dans le code).
- Évite d'effacer les données du site Safari sans avoir exporté ta bibliothèque.
- Le prototype utilise une base IndexedDB locale et ne transmet pas les notes à un serveur.

## Prochaine étape conseillée
Ajouter une page « Sources », un écran de sauvegarde/restauration accessible depuis l'interface, des liens cliquables entre fiches, puis améliorer le système de révision.
