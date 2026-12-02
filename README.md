# Carnet trilingue

Appli d'apprentissage pour l'italien, l'anglais et le français. Elle s'installe sur un téléphone Android depuis le navigateur, sans passer par le Play Store.

Ce qu'elle contient :

- **Aujourd'hui** : le programme du jour à cocher (environ 2 h 30), l'immersion libre et la régularité sur 30 jours.
- **Cartes** : révision à répétition espacée, avec des paquets de départ. On peut en ajouter de nouvelles en collant la liste que Claude prépare.
- **Tuteur** : conversation corrigée et correction de texte. Le bouton prépare les consignes et ouvre l'appli Claude.
- **Écoute** : dictée et prononciation, avec la voix et le micro du téléphone.

## Installer sur Android

1. Ouvre l'adresse de l'appli dans **Chrome**.
2. Touche **Installer l'appli** en haut de l'écran. Si le bouton n'apparaît pas, passe par le menu ⋮ de Chrome, puis **Installer l'application** (ou **Ajouter à l'écran d'accueil**).
3. L'icône Carnet apparaît sur l'écran d'accueil. L'appli s'ouvre ensuite en plein écran, même sans connexion.

## Bon à savoir

- **Tes données restent sur le téléphone.** Elles ne sont envoyées nulle part. Fais une sauvegarde de temps en temps : Aujourd'hui → Réglages et sauvegarde → Télécharger une sauvegarde.
- **Voix** : l'appli utilise la synthèse vocale du téléphone. Si une langue manque, va dans Paramètres → Gestion générale (ou Système) → Synthèse vocale, et installe l'italien et l'anglais.
- **Micro** : la reconnaissance vocale de Chrome a besoin d'Internet.
- **Tuteur** : il passe par ton compte Claude et demande une connexion.

## Mettre à jour l'appli

Après une modification d'`index.html`, change la valeur de `VERSION` dans `sw.js` (par exemple `carnet-v2`), puis publie. Les téléphones récupèrent la nouvelle version à l'ouverture suivante.

## Fichiers

| Fichier | Rôle |
| --- | --- |
| `index.html` | toute l'appli : contenu, interface, logique |
| `sw.js` | fonctionnement hors ligne |
| `manifest.webmanifest` | nom, icônes et affichage de l'appli installée |
| `icon-*.png`, `apple-touch-icon.png` | icônes |
