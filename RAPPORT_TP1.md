# RAPPORT DE TRAVAUX PRATIQUES : CONTENEURISATION D'APPLICATIONS
**Module :** Conduite de Projet (Agile, DevOps, Kanban) [cite: 79]  
**Auteur :** BISSA WILLIAMS [cite: 80]  
**Établissement :** École Supérieure Française - KEYCE [cite: 81]

---

## 1. Introduction
Ce premier TP dédié à la méthodologie DevOps porte sur la conteneurisation d'une application web à l'aide de Docker[cite: 83]. L'objectif est de transformer un environnement de développement local en une image standardisée et portable[cite: 84].

## 2. Environnement Technique
L'infrastructure repose sur le framework **Flask (Python)**[cite: 86].
* **app.py** : Code applicatif avec une interface personnalisée pour un rendu professionnel[cite: 89].
* **requirements.txt** : Gestion des dépendances (Flask)[cite: 90].
* **Dockerfile** : Script d'automatisation définissant l'image de base (Python 3.9) et les instructions de lancement[cite: 91].

## 3. Méthodologie et Mise en œuvre
Le projet a été réalisé selon un flux de travail rigoureux[cite: 93]:
1. **Construction (Build)** : Création de l'image locale nommée `bissa-flask-app`[cite: 94].
2. **Tagging** : Identification de l'image pour la lier au dépôt distant Docker Hub[cite: 95].
3. **Publication (Push)** : Téléchargement de l'image sur le registre public[cite: 96].
4. **Déploiement (Run)** : Instanciation du conteneur pour valider le fonctionnement sur le port 5000[cite: 97].

## 4. Livrables et Preuves de Succès
Le travail est entièrement documenté et accessible via les liens suivants :
* **Dépôt GitHub** : [https://github.com/wilson1759/bissawilliams1](https://github.com/wilson1759/bissawilliams1) [cite: 100]
* **Registre Docker Hub** : [https://hub.docker.com/r/wilsonlove995084/bissa-flask-app](https://hub.docker.com/r/wilsonlove995084/bissa-flask-app) [cite: 101]

### Résultat Visuel
Une fois le conteneur actif, l'application affiche le message de confirmation :  
> *"Bonjour à tous, Ceci est une simple application conteneuriser avec Docker par bissa!"* [cite: 104]

## 5. Conclusion
Ce TP a permis de valider la maîtrise des concepts de base de Docker (Dockerfile, Images, Conteneurs)[cite: 117]. Cette étape constitue le socle technique indispensable pour la mise en place du pipeline CI/CD avec Jenkins[cite: 118].
