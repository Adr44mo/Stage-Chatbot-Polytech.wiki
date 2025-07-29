# Gestion des Documents

La gestion des documents dans le chatbot Polytech repose sur un pipeline automatisé qui permet de transformer des sources variées (sites web, PDFs, etc.) en une base de données optimisée pour la recherche sémantique.

## Principes généraux
- Collecte automatisée des données (scraping web, import de fichiers)
- Traitement intelligent des documents (classification, enrichissement, validation)
- Vectorisation et stockage pour la recherche augmentée (RAG)
- Suivi et monitoring du processus

Ce système garantit que chaque document est analysé, enrichi et indexé pour être exploitable par le chatbot, tout en assurant la traçabilité et la qualité des données.

## Fonctionnement global
1. **Collecte** : Les sources documentaires sont récupérées automatiquement ou manuellement.
2. **Traitement** : Les documents sont normalisés, enrichis par IA et validés.
3. **Vectorisation** : Les contenus sont découpés (chunking) et transformés en embeddings pour la recherche sémantique.
4. **Stockage** : Les documents et leurs métadonnées sont stockés dans une base dédiée.

## Pour aller plus loin
Retrouvez les détails techniques et les exemples d’implémentation dans les modules suivants :
- [Document Handler - Pipeline de Préparation RAG](https://github.com/Adr44mo/Stage-Chatbot-Polytech/blob/main/Document_handler/README.md)

- [Scraping web](https://github.com/Adr44mo/Stage-Chatbot-Polytech/blob/main/Document_handler/scraping/README.md)
- [Pipeline principal (New Filler)](https://github.com/Adr44mo/Stage-Chatbot-Polytech/blob/main/Document_handler/new_filler/README.md)
- [Vectorisation et préparation RAG](https://github.com/Adr44mo/Stage-Chatbot-Polytech/blob/main/Document_handler/new_filler/Vectorisation/README.md)

---
