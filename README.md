# Mod-lisation-NLP-pour-la-classification-des-SMS-spam-avec-r-gression-logistique

Contexte du projet

Les SMS spam représentent une part importante des communications numériques et peuvent contenir des publicités non sollicitées, des tentatives d'arnaque ou des liens malveillants. Il est donc essentiel de développer des outils capables de filtrer automatiquement ces messages.

Dans ce projet, l'objectif est de construire un modèle de classification capable de distinguer les messages spam des messages ham (messages légitimes). Pour cela nous utilisons des techniques de traitement automatique du langage naturel (NLP) afin de nettoyer et transformer les textes, puis nous appliquons un modèle de régression logistique pour effectuer la classification.

Le pipeline comprend plusieurs étapes : le prétraitement du texte (mise en minuscules, suppression des mots vides, lemmatisation), la vectorisation des messages avec TF-IDF et n-grams, puis l’entraînement d’un modèle de classification. Les performances du modèle sont évaluées à l’aide de métriques adaptées aux jeux de données déséquilibrés, telles que la precision, le recall et le F1-score.

Ce projet illustre la mise en œuvre complète d’un pipeline de classification de texte, depuis la préparation des données jusqu’à la prédiction de nouveaux messages.
