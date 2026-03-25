# Analyse Automatisée des Comptes Rendus Médicaux

Ce projet utilise des techniques de Traitement du Langage Naturel (NLP) en Python pour extraire, structurer et analyser des informations clés à partir d'un corpus de 30 comptes rendus médicaux. L'objectif est de transformer du texte non structuré en données exploitables pour en dégager des tendances.

![Nuage de mots des diagnostics](resultats/wordcloud_diagnostics.png)

##  Objectifs

*   **Extraction Automatisée :** Lire et extraire le contenu de multiples fichiers `.docx` contenus dans une archive `.zip`.
*   **Nettoyage et Prétraitement :** Appliquer des techniques NLP pour nettoyer le texte, notamment la lemmatisation avec **Spacy** et la suppression des mots-vides avec **NLTK**.
*   **Extraction d'Informations Structurées :** Utiliser des expressions régulières (regex) pour identifier et extraire des champs spécifiques comme les symptômes, les diagnostics et les traitements.
*   **Analyse Statistique :** Calculer des métriques simples comme l'âge moyen des patients et identifier les symptômes et diagnostics les plus fréquents.
*   **Visualisation des Données :** Créer des graphiques clairs (histogrammes, nuages de mots) pour présenter les résultats de l'analyse.

##  Technologies et Bibliothèques

*   **Langage :** Python 3
*   **Analyse de données :** Pandas
*   **NLP :** Spacy, NLTK
*   **Visualisation :** Matplotlib, WordCloud
*   **Manipulation de fichiers :** `os`, `zipfile`, `python-docx`

##  Résultats Clés

L'analyse a permis de mettre en évidence les tendances et informations suivantes :

#### Top 10 des Symptômes
Le symptôme le plus fréquemment rapporté est la **fièvre**, suivi par la **douleur** et la **fatigue**. L'histogramme ci-dessous détaille la fréquence des 10 principaux symptômes.

![Top 10 des Symptômes](resultats/top_symptomes.png)

#### Diagnostics Principaux
Les diagnostics posés sont variés, avec une prédominance de conditions comme le **paludisme**, les **gastro-entérites virales** et diverses **infections aiguës**, comme l'illustre le nuage de mots en haut de cette page.

## Comment l'utiliser ?

#### 1. Prérequis

Assurez-vous d'avoir Python 3 installé. Ensuite, installez les bibliothèques nécessaires via pip :
```bash
pip install pandas matplotlib wordcloud spacy nltk python-docx