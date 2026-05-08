# 🌌 TP3 : Filtres Actifs à base d'AOP - Structure Sallen-Key

[![Thème](https://img.shields.io/badge/Thème-Astronomic_Violet_Blue-7b2cbf?style=flat-square)](#)
[![Technologies](https://img.shields.io/badge/Stack-HTML5_%7C_MathJax_%7C_Chart.js-4cc9f0?style=flat-square)](#)
[![Déploiement](https://img.shields.io/badge/Deploy-GitHub_Pages-success?style=flat-square)](#)

Ce dépôt héberge une application web interactive et monolithique développée pour l'étude théorique et la simulation des **filtres actifs du second ordre utilisant la topologie de Sallen-Key** (Passe-Bas et Passe-Haut).

Le projet fusionne une présentation académique rigoureuse avec une interface utilisateur moderne, s'appuyant sur un thème sombre "Astronomic Google Pixel Violet Blue".

## 📑 Sommaire
- [Aperçu du Projet](#aperçu-du-projet)
- [Fonctionnalités Principales](#fonctionnalités-principales)
- [Contexte Académique](#contexte-académique)
- [Instructions de Déploiement](#-instructions-de-déploiement-important)
- [Crédits](#crédits)

## 🚀 Aperçu du Projet

Ce TP illustre le passage des équations nodales complexes vers les fonctions de transfert canoniques pour les configurations Sallen-Key. 
**Note analytique majeure de ce projet :** Une démonstration mathématique complète y est incluse pour corriger une erreur typographique courante concernant la forme canonique du filtre passe-haut du second ordre (prouvant que le numérateur est régi par $c \cdot p^2$ et non $c \cdot p$).

## ✨ Fonctionnalités Principales

* 🎨 **Design Thématique** : Interface "Dark Space" avec effets néon (Violet/Bleu) garantissant une immersion visuelle et une lisibilité parfaite des données techniques.
* 📐 **Schémas Vectoriels (SVG) 100% Code** : Représentations graphiques vectorielles des circuits Sallen-Key (Passe-Bas et Passe-Haut) dessinées en pur code HTML/CSS, sans dépendre d'images externes.
* 🧮 **Démonstrations Mathématiques (MathJax)** : Calculs détaillés de A à Z avec un rendu typographique LaTeX professionnel :
    * Remplacement des impédances ($Z_1, Z_2, Z_3, Z_4$).
    * Simplification et identification avec les formes canoniques.
    * Application numérique exacte ($R=10k\Omega, C=10nF, K=2$).
* 📊 **Diagrammes de Bode (Chart.js)** : Tracés dynamiques et interactifs séparant le Gain (dB) et la Phase (°) pour observer clairement les fréquences de cassure et le comportement asymptotique.

## 🎓 Contexte Académique

Projet réalisé dans le cadre du module d'**Électronique Appliquée** (Master 1 Automatique et Informatique Industrielle - USTHB). L'objectif est d'étudier la réponse en fréquence et les caractéristiques d'atténuation des filtres actifs.

* **Présenté à :** Dr. Laib

## ⚡ Instructions de Déploiement (Important)

Ce projet est contenu dans un unique fichier HTML. Pour un déploiement fluide sur GitHub Pages :

1. Déposez le fichier `index.html` à la racine de votre dépôt.
2. **Crucial :** Créez un fichier vide nommé **`.nojekyll`** (avec le point) à la racine du dépôt. Cela force GitHub à bypasser son moteur de build Jekyll, ce qui permet un déploiement instantané de ce fichier HTML pur.
3. Dans les paramètres de votre dépôt (**Settings** > **Pages**), sélectionnez la branche `main` et le dossier `/ (root)`, puis sauvegardez.

## 👨‍💻 Crédits

**Créé et développé par :** Dahane Ahmed Lamine
