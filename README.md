# 👕 La Table du Fond (LTDF) — Boutique de vêtements fictive

> *"La mode à votre table"*

Bienvenue sur le dépôt de **La Table du Fond (LTDF)**, un site vitrine réalisé dans le cadre d'un projet de cours en **HTML** et **CSS**. Ce projet met en scène une boutique de prêt-à-porter fictive située au 24 Rue Jeanne d'Arc à Orléans.

---

## 🎯 Objectifs du projet

Ce projet a été conçu pour mettre en pratique les fondamentaux du développement web front-end sans utiliser de JavaScript ni de framework :
- Structurer un site multi-pages avec du **HTML sémantique** (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`).
- Créer une identité visuelle cohérente (palette de couleurs bleu marine `#0d377c` et crème `#FAF3E3`).
- Maîtriser la mise en page moderne avec **CSS Grid** et **Flexbox**.
- Concevoir un site **100 % responsive** adapté aux ordinateurs, tablettes et smartphones.
- Réaliser un formulaire de contact accessible et ergonomique sur mobile.
- Ajouter du dynamisme grâce aux transitions et animations CSS (`@keyframes`) tout en respectant les préférences d'accessibilité.

---

## 🗂️ Architecture du projet

Le projet est organisé de manière simple et claire :

```text
LTDF/
├── index.html          # Page d'accueil (présentation, aperçu des nouveautés, horaires)
├── produits.html       # Catalogue complet des vêtements et accessoires
├── contact.html        # Formulaire de contact et informations pratiques
├── style.css           # Feuille de style unique gérant le design, le responsive et les animations
├── FICHE-PROJET.md     # Cahier des charges et préparation initiale du projet
└── images/             # Dossier contenant les visuels de la boutique et des articles (générés par IA)
```

---

## ✨ Fonctionnalités et points techniques

- **Design Responsive (`@media (max-width: 699px)`) :**
  - **Typographie fluide :** Titre principal adaptatif grâce à `clamp(2rem, 6vw, 3rem)`.
  - **Navigation adaptative :** Menu sticky sur grand écran qui passe en colonne (`position: static`) sur téléphone pour libérer l'espace de lecture.
  - **Mise en page intelligente :** Passage de la présentation sur une colonne et affichage des articles en grille de 2 colonnes compactes sur mobile.
  - **Images maîtrisées :** Règles fluides (`max-width: 100%; height: auto;`) évitant tout débordement horizontal.
- **Catalogue produits (`produits.html`) :** Affichage en grille adaptative (`grid-template-columns: repeat(auto-fit, minmax(220px, 1fr))`) de 9 articles (T-shirt, chemise, pulls, casquette, écharpe, jogging, jean, doudoune).
- **Mise en avant des promotions :** Carte spéciale avec bordure rouge, prix barré et pastille animée (`@keyframes pulsation`).
- **Accessibilité renforcée :**
  - Prise en charge de `@media (prefers-reduced-motion: reduce)` pour couper les animations et transitions chez les utilisateurs sensibles aux mouvements.
  - Gestion visible de la navigation au clavier (`:focus` avec contour doré).
- **Formulaire de contact optimisé (`contact.html`) :** Champs typés (`text`, `email`, `select`, `textarea`) avec attributs `autocomplete` (`name`, `email`) et largeur maîtrisée (`max-width: 520px`).
- **Intégration locale :** Lien direct vers Google Maps pour localiser la boutique au 24 Rue Jeanne d'Arc à Orléans.

---

## 🚀 Comment visualiser le site ?

- **En ligne (GitHub Pages) :** Rends-toi directement sur [https://kenari01.github.io/LTDF-Boutique-fictive/](https://kenari01.github.io/LTDF-Boutique-fictive/).
- **En local :**
  1. Télécharge ou clone ce dépôt sur ton ordinateur.
  2. Ouvre simplement le fichier `index.html` dans ton navigateur web préféré (Chrome, Firefox, Edge, Safari...).

---

## 🛠️ Technologies utilisées

- **HTML** (Balises sémantiques, formulaires accessibles)
- **CSS** (Flexbox, CSS Grid, Media Queries, `clamp()`, Animations `@keyframes`)

---

*Projet étudiant — Boutique fictive créée à des fins pédagogiques. L'ensemble des visuels et photographies du site ont été générés par intelligence artificielle (IA).*     



