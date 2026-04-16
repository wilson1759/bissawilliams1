# Rapport de TP 2 : Mise en œuvre d'une Pipeline CI/CD avec Jenkins et Docker 

**Étudiant :** Bissa Williams [cite: 2]
**Niveau :** Master 1 [cite: 3]
**Sujet :** Automatisation du cycle de vie d'une application Flask (Clonage, Build, Push) [cite: 4]

---

## 1. Introduction
Ce TP avait pour objectif la mise en place d'une chaîne d'intégration et de déploiement continus (CI/CD)[cite: 5, 6]. L'enjeu était d'automatiser le passage du code source stocké sur GitHub vers une image prête à l'emploi sur Docker Hub, en utilisant Jenkins comme chef d'orchestre sur un environnement WSL (Ubuntu)[cite: 7].

## 2. Architecture Technique
Le pipeline repose sur trois piliers technologiques[cite: 8, 9]:
* **Gestionnaire de version :** GitHub (Dépôt : bissawilliams1).
* **Outil CI/CD :** Jenkins (tournant sur le port 8081)[cite: 12].
* **Conteneurisation :** Docker & Docker Hub (Registry : wilsonlove995084)[cite: 13].

## 3. Configuration du Pipeline
Le cœur de l'automatisation réside dans le fichier jenkins/pipeline.yml[cite: 14, 15]. Ce script définit trois étapes cruciales[cite: 16]:
* **Clonage :** Récupération du code source depuis la branche main de GitHub[cite: 17].
* **Image :** Construction de l'image Docker à partir du Dockerfile de l'application Flask[cite: 18].
* **Publication :** Authentification et envoi (push) de l'image vers le registre Docker Hub[cite: 18].

## 4. Difficultés Rencontrées et Solutions
Le projet a permis de confronter plusieurs problématiques réelles de l'administration système[cite: 20, 21]:
* **Gestion des accès :** Suite à l'oubli des identifiants Jenkins, une intervention directe sur le fichier config.xml a été nécessaire pour désactiver la sécurité[cite: 22].
* **Erreur de Parsing XML :** Correction d'une erreur de syntaxe XML qui empêchait le démarrage du serveur[cite: 23].
* **Conflit de Port :** Résolution de l'erreur Address already in use en identifiant et tuant les processus occupant le port 8081[cite: 24].
* **Gestion des Secrets :** Configuration des Credentials dans Jenkins pour sécuriser l'identifiant docker-hub-credentials[cite: 25].

## 5. Résultats et Validation
Le succès du TP est validé par deux éléments tangibles[cite: 26, 27]:
1. **Le Stage View de Jenkins :** L'interface affiche un enchaînement de blocs verts pour les trois étapes (Clonage, Image, Publication)[cite: 28].
2. **Docker Hub :** L'image wilsonlove995084/bissa-flask-app:latest est disponible en ligne[cite: 29].

## 6. Conclusion
Ce TP a permis de démontrer la capacité à configurer un environnement DevOps complet[cite: 30, 31]. La maîtrise de la gestion des erreurs système sous Linux (WSL) est un atout majeur pour ce cursus Master 1[cite: 32].

---
**Liens de validation :**
* Jenkins: http://localhost:8081/job/bissa12/ [cite: 34]
* Docker Hub: https://hub.docker.com/repository/docker/wilsonlove995084/bissa-flask-app/ [cite: 35]
