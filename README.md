# 👕 La Table du Fond (LTDF) — Boutique de vêtements fictive

> *"La mode à votre table"*

Bienvenue sur le dépôt de **La Table du Fond (LTDF)**, un site vitrine réalisé dans le cadre d'un projet de cours en **HTML** et **CSS**. Ce projet met en scène une boutique de prêt-à-porter fictive située au 24 Rue Jeanne d'Arc à Orléans.

---

## 🎯 Objectifs du projet

Ce projet a été conçu sur neuf jours pour mettre en pratique les fondamentaux du développement web front-end sans utiliser de JavaScript ni de framework :
* Structurer un site multi-pages avec du **HTML sémantique** (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`).
* Créer une identité visuelle cohérente (palette de couleurs bleu marine `#0d377c` et crème `#FAF3E3`).
* Maîtriser la mise en page moderne avec **CSS Grid** et **Flexbox**.
* Concevoir un formulaire de contact fonctionnel visuellement et accessible.
* Ajouter du dynamisme grâce aux transitions et animations CSS (`@keyframes`).

---

## 🗂️ Architecture du projet

Le projet est organisé de manière simple et claire :

```text
LTDF/
├── index.html          # Page d'accueil (présentation, aperçu des nouveautés, horaires)
├── produits.html       # Catalogue complet des vêtements et accessoires
├── contact.html        # Formulaire de contact et informations pratiques
├── style.css           # Feuille de style unique gérant le design et le responsive
├── FICHE-PROJET.md     # Cahier des charges et préparation initiale du projet
└── images/             # Dossier contenant les visuels de la boutique et des articles
```

---

## ✨ Fonctionnalités et points techniques

* **Navigation fluide :** Menu sticky (`position: sticky`) permettant de naviguer entre les différentes pages et de pointer directement vers la section des horaires (`index.html#horaire`).
* **Catalogue produits (`produits.html`) :** Affichage en grille adaptative (`grid-template-columns: repeat(auto-fit, minmax(220px, 1fr))`) de 9 articles (T-shirt, chemise, pulls, casquette, écharpe, jogging, jean, doudoune).
* **Mise en avant des promotions :** Carte spéciale avec bordure rouge, prix barré et pastille animée (`@keyframes pulsation`) respectant les préférences d'accessibilité (`prefers-reduced-motion`).
* **Formulaire de contact (`contact.html`) :** Champs typés (`text`, `email`, `select`, `textarea`) avec gestion des états `:focus` pour l'accessibilité clavier.
* **Intégration locale :** Lien direct vers Google Maps pour localiser la boutique à Orléans.

---

## 🚀 Comment visualiser le site ?

- **En ligne (GitHub Pages) :** Rends-toi directement sur [https://kenari01.github.io/LTDF-Boutique-fictive/](https://kenari01.github.io/LTDF-Boutique-fictive/).
- **En local :**
  1. Télécharge ou clone ce dépôt sur ton ordinateur.
  2. Ouvre simplement le fichier `index.html` dans ton navigateur web préféré (Chrome, Firefox, Edge, Safari...).

---

## 🛠️ Technologies utilisées

* **HTML**
* **CSS** (Flexbox, CSS Grid, Animations, Variables/Couleurs personnalisées)

---

*Projet étudiant — Boutique fictive créée à des fins pédagogiques.*
