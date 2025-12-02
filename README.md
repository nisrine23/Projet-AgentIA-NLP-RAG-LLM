# 📝 Chatbot RAG pour la Gestion de Projet

Ce notebook implémente un système de Retrieval Augmented Generation (RAG) pour créer un chatbot interactif capable de répondre à des questions sur le management de projet, en se basant sur un document PDF fourni.

## Fonctionnalités :
- **Extraction de texte** à partir de fichiers PDF.
- **Nettoyage et découpage** du texte en 'chunks' pour une meilleure gestion.
- **Génération d'embeddings** pour les chunks de texte à l'aide de `SentenceTransformer`.
- **Indexation FAISS** pour une recherche rapide et efficace des chunks pertinents.
- **Pipeline RAG** intégrant un modèle de langage (TinyLlama) pour générer des réponses cohérentes et contextuelles.
- **Interface utilisateur Gradio** pour interagir facilement avec le chatbot.

## Comment l'utiliser :
1. **Installer les librairies nécessaires** (Cellule 1).
2. **Connecter Google Drive** et spécifier le chemin de votre PDF de cours de management de projet (Cellule 2).
3. **Exécuter les cellules suivantes** pour nettoyer le texte, créer les embeddings et l'index FAISS (Cellule 3 et 4).
4. **Lancer le pipeline RAG et l'interface Gradio** (Cellule 5, 6 et 7) pour commencer à poser vos questions au chatbot.

Le chatbot utilisera le contenu du PDF pour fournir des réponses précises et pertinentes sur le sujet.
