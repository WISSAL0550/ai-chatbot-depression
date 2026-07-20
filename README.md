## Conception et développement d’un chatbot basé sur un questionnaire structuré pour la détection de la dépression chez les étudiants

## Description du projet

Ce projet consiste à concevoir et développer une application web intelligente permettant de détecter précocement les signes de dépression chez les étudiants universitaires à l'aide du questionnaire clinique PHQ-9 (Patient Health Questionnaire-9). L'objectif est de fournir un outil d'aide au dépistage capable d'analyser les réponses des utilisateurs, d'estimer automatiquement leur score PHQ-9 grâce à un modèle d'intelligence artificielle, puis de générer des recommandations adaptées à leur niveau de risque.

L'application ne remplace en aucun cas un professionnel de santé. Elle constitue un outil de sensibilisation et d'aide à l'orientation, permettant aux étudiants d'obtenir une première évaluation de leur état psychologique.

## Fonctionnalités principales

- Authentification sécurisée des utilisateurs avec JWT.
- Création et gestion des sessions d'évaluation PHQ-9.
- Réponse aux neuf questions du questionnaire PHQ-9.
- Enregistrement automatique des réponses dans la base de données.
- Prédiction du score total PHQ-9 à l'aide d'un modèle BERT fine-tuné.
- Classification du niveau de dépression selon les seuils du PHQ-9.
- Génération de recommandations personnalisées à l'aide d'un système RAG (Retrieval-Augmented Generation).
- Consultation de l'historique des évaluations.
- Tableau de bord permettant de visualiser les résultats précédents.
- Gestion du profil utilisateur.

## Architecture du système

Le projet repose sur une architecture en microservices composée de trois parties principales :

Frontend

Développé avec React.js, il offre une interface utilisateur moderne permettant :

- l'inscription et la connexion ;
- le remplissage du questionnaire PHQ-9 ;
- la consultation des résultats ;
- l'affichage de l'historique et du tableau de bord.

Backend

Développé avec Spring Boot, il assure :

- la gestion des utilisateurs ;
- l'authentification via JWT ;
- la gestion des sessions PHQ-9 ;
- la communication avec le microservice d'intelligence artificielle ;
- la persistance des données dans MySQL.

Microservice IA

Développé avec Python et FastAPI, il est responsable de :

- la réception des réponses du questionnaire ;
- la prédiction du score total PHQ-9 grâce à un modèle BERT fine-tuné ;
- la récupération de recommandations pertinentes via un système RAG basé sur LangChain et Qdrant ;
- le retour du score, du niveau de dépression et des recommandations au backend.

## Technologies utilisées

Frontend

- React.js
- React Router
- Axios
- Bootstrap
- Recharts

Backend

- Java 21
- Spring Boot
- Spring Security
- JWT
- Spring Data JPA
- Hibernate
- MySQL
- Maven

Intelligence Artificielle

- Python
- FastAPI
- PyTorch
- Transformers
- BERT (Fine-tuning)
- Sentence Transformers
- LangChain
- Qdrant

## Flux de fonctionnement

1. L'utilisateur crée un compte ou se connecte.
2. Il démarre une nouvelle session d'évaluation.
3. Il répond aux neuf questions du questionnaire PHQ-9.
4. Les réponses sont enregistrées par le backend.
5. Le backend envoie les réponses au microservice IA.
6. Le modèle BERT prédit le score total PHQ-9.
7. Le système RAG génère des recommandations adaptées.
8. Le backend enregistre le score, le niveau et les recommandations.
9. Les résultats sont affichés à l'utilisateur et conservés dans son historique.

## Objectifs

- Faciliter le dépistage précoce de la dépression chez les étudiants.
- Exploiter l'intelligence artificielle pour automatiser l'évaluation du questionnaire PHQ-9.
- Fournir des recommandations personnalisées en fonction du niveau de dépression détecté.
- Sensibiliser les étudiants à l'importance de la santé mentale.
- Développer une architecture moderne combinant développement web et intelligence artificielle.

## Avertissement

Cette application est destinée à un usage éducatif et de sensibilisation. Les résultats fournis ne constituent pas un diagnostic médical et ne remplacent pas une consultation auprès d'un professionnel de santé qualifié. Toute personne présentant des symptômes persistants de dépression est encouragée à consulter un médecin ou un psychologue.
