---
title: "Analyse de données à grande échelle avec PySpark"

---

# 🚀 Analyse de données à grande échelle avec PySpark

## 📘 Contexte du projet
Ce projet a pour objectif d’explorer et d’analyser un grand jeu de données à l’aide de **PySpark**, un framework de traitement distribué basé sur **Apache Spark**.  
L’objectif principal est d’effectuer différentes requêtes exploratoires et agrégations afin d’extraire des insights pertinents à partir d’un volume de données conséquent.

## 🧠 Motivation
Lorsqu’on manipule un grand volume de données (plusieurs millions de lignes), **Python seul** — notamment avec **Pandas** — atteint rapidement ses limites.  
En effet :

- Les **traitements sont réalisés en mémoire** sur une seule machine ;  
- Les **temps de calcul augmentent considérablement** avec la taille du dataset ;  
- Le **risque de dépassement de mémoire (Out of Memory)** devient fréquent ;  
- La **scalabilité** est limitée : il est difficile d’exploiter plusieurs cœurs ou plusieurs nœuds.

## ⚙️ Pourquoi PySpark ?
Pour dépasser ces limitations, ce projet utilise **PySpark**, qui offre :

- 🔹 **Traitement distribué** : les calculs sont répartis sur plusieurs nœuds pour traiter des volumes massifs ;  
- 🔹 **Résilience aux pannes** grâce à l’architecture RDD (Resilient Distributed Dataset) ;  
- 🔹 **Compatibilité Python** tout en bénéficiant de la puissance du moteur Spark ;    
- 🔹 **Interopérabilité** avec différents formats de données : CSV, Parquet, JSON, Hive, etc.

## 🧩 Objectifs du projet
- Charger un grand jeu de données dans PySpark ;  
- Réaliser une **analyse exploratoire** (EDA) avec des fonctions Spark SQL 
