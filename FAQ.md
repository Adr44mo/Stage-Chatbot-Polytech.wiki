# ❓ FAQ - Questions Fréquentes

## 🚀 Installation et Configuration

### Q: Quels sont les prérequis système ?
**R:** Le système nécessite :
- Python 3.12+ 
- Node.js 18+
- Docker 24+
- 4 GB RAM minimum
- 10 GB d'espace disque

### Q: Comment obtenir une clé OpenAI ?
**R:** 
1. Créez un compte sur [platform.openai.com](https://platform.openai.com)
2. Accédez à la section "API Keys"
3. Créez une nouvelle clé secrète
4. Ajoutez la clé dans votre fichier `.env`

![OpenAI Key Setup](images/openai-key-setup.png)
*Configuration de la clé OpenAI*

### Q: Le système fonctionne-t-il sans Docker ?
**R:** Oui, vous pouvez installer manuellement :
- PostgreSQL pour la base de données
- Redis pour le cache
- Chroma DB pour les embeddings
- Suivez le guide [Installation Manuelle](Installation#installation-manuelle)

### Q: Comment changer le port par défaut ?
**R:** Modifiez les variables dans `.env` :
```env
API_PORT=8080
FRONTEND_PORT=3001
```

## 🤖 Utilisation du Chatbot

### Q: Comment poser une question efficace ?
**R:** Soyez spécifique et donnez du contexte :
- ✅ "Quels sont les prérequis pour le cours de Machine Learning en M2 ?"
- ❌ "Cours ML ?"

### Q: Le chatbot peut-il répondre en anglais ?
**R:** Oui, le système supporte plusieurs langues. Changez la langue dans les paramètres utilisateur.

![Language Settings](images/language-settings.png)
*Configuration des langues*

### Q: Comment sauvegarder mes conversations ?
**R:** Utilisez l'icône "Exporter" dans l'historique des conversations. Formats disponibles : PDF, TXT, JSON.

### Q: Puis-je utiliser le chatbot hors ligne ?
**R:** Non, le chatbot nécessite une connexion internet pour :
- Accéder aux modèles LLM
- Synchroniser les données
- Mettre à jour les documents

## 📚 Documents et Données

### Q: Quels formats de documents sont supportés ?
**R:** Formats supportés :
- PDF (.pdf)
- Microsoft Word (.docx)
- Texte brut (.txt)
- Markdown (.md)
- HTML (.html)

### Q: Comment ajouter mes propres documents ?
**R:** 
1. Connectez-vous en tant qu'administrateur
2. Accédez à "Gestion des Documents"
3. Cliquez sur "Ajouter un document"
4. Uploadez votre fichier
5. Attendez l'indexation automatique

![Document Upload](images/document-upload.png)
*Interface d'upload de documents*

### Q: Combien de documents puis-je ajouter ?
**R:** 
- **Utilisateur standard** : 10 documents max
- **Administrateur** : Illimité
- **Taille max par fichier** : 10 MB

### Q: Les documents sont-ils automatiquement mis à jour ?
**R:** Non, vous devez manuellement re-uploader les versions mises à jour. Une fonctionnalité de synchronisation automatique est prévue.

## 🔐 Sécurité et Permissions

### Q: Comment réinitialiser mon mot de passe ?
**R:** 
1. Cliquez sur "Mot de passe oublié" sur la page de connexion
2. Entrez votre email
3. Suivez les instructions reçues par email
4. Créez un nouveau mot de passe

### Q: Mes données sont-elles privées ?
**R:** Oui, le système respecte la confidentialité :
- Conversations chiffrées
- Données stockées localement
- Aucun partage avec des tiers
- Conformité RGPD

### Q: Comment devenir administrateur ?
**R:** Contactez l'administrateur système actuel. Seul un admin peut promouvoir un utilisateur.

## 🛠️ Problèmes Techniques

### Q: Le chatbot ne répond pas, que faire ?
**R:** Vérifiez dans l'ordre :
1. Connexion internet
2. Statut des services : `docker-compose ps`
3. Logs d'erreur : `docker-compose logs`
4. Redémarrage : `docker-compose restart`

### Q: Erreur "OpenAI API Key Invalid"
**R:** 
1. Vérifiez votre clé dans `.env`
2. Testez la clé : `curl https://api.openai.com/v1/models -H "Authorization: Bearer YOUR_KEY"`
3. Vérifiez les quotas sur OpenAI
4. Redémarrez les services

### Q: La base de données ne démarre pas
**R:** 
```bash
# Vérification des logs
docker logs polytech-postgres

# Nettoyage et redémarrage
docker-compose down
docker volume rm polytech_postgres_data
docker-compose up -d postgres
```

### Q: Erreur "Port already in use"
**R:** 
```bash
# Trouvez le processus utilisant le port
netstat -tulpn | grep :8000

# Tuez le processus
sudo kill -9 PID_NUMBER

# Ou changez le port dans .env
API_PORT=8080
```

## 🚀 Performance et Optimisation

### Q: Comment améliorer les temps de réponse ?
**R:** 
1. Augmentez la RAM allouée à Docker
2. Utilisez un SSD pour le stockage
3. Optimisez la configuration Redis
4. Réduisez la taille des documents

### Q: Le système consomme beaucoup de mémoire
**R:** 
- Ajustez les paramètres Docker :
```yaml
services:
  api:
    mem_limit: 512m
  postgres:
    mem_limit: 256m
```

### Q: Comment surveiller les performances ?
**R:** Accédez aux métriques :
- **Grafana** : http://localhost:3001
- **Metrics API** : http://localhost:8000/metrics
- **Logs** : `tail -f logs/app.log`

## 📱 Interface et Expérience

### Q: L'interface est-elle responsive ?
**R:** Oui, l'interface s'adapte automatiquement aux écrans mobiles, tablettes et desktop.

### Q: Comment changer le thème ?
**R:** 
1. Cliquez sur votre avatar (coin supérieur droit)
2. Sélectionnez "Paramètres"
3. Choisissez "Thème" : Clair, Sombre, ou Auto

![Theme Selection](images/theme-selection.png)
*Sélection du thème*

### Q: Puis-je personnaliser l'interface ?
**R:** Les options de personnalisation incluent :
- Couleurs du thème
- Taille de police
- Langue de l'interface
- Notifications

## 🔄 Mises à jour et Maintenance

### Q: Comment mettre à jour le système ?
**R:** 
```bash
# Sauvegarde des données
docker-compose exec postgres pg_dump -U postgres polytech_chatbot > backup.sql

# Mise à jour du code
git pull origin main

# Reconstruction des images
docker-compose build --no-cache

# Redémarrage
docker-compose down
docker-compose up -d
```

### Q: À quelle fréquence mettre à jour ?
**R:** Recommandations :
- **Mises à jour de sécurité** : Immédiatement
- **Fonctionnalités** : Mensuellement
- **Dépendances** : Trimestriellement

### Q: Comment sauvegarder mes données ?
**R:** 
```bash
# Sauvegarde automatique
./scripts/backup.sh

# Sauvegarde manuelle
docker-compose exec postgres pg_dump -U postgres polytech_chatbot > backup_$(date +%Y%m%d).sql
```

## 📊 Analyse et Statistiques

### Q: Puis-je voir les statistiques d'utilisation ?
**R:** Oui, en tant qu'administrateur :
1. Accédez au "Dashboard Admin"
2. Consultez les métriques :
   - Nombre de questions par jour
   - Utilisateurs actifs
   - Types de questions populaires
   - Temps de réponse moyen

![Analytics Dashboard](images/analytics-dashboard.png)
*Dashboard d'analyse*

### Q: Comment exporter les données d'analyse ?
**R:** 
- **CSV** : Bouton "Exporter" dans le dashboard
- **API** : `GET /api/analytics/export`
- **Rapports** : Génération automatique mensuelle

## 🌐 Déploiement et Production

### Q: Comment déployer en production ?
**R:** Suivez le guide [Déploiement](Deploiement) :
1. Configuration des variables d'environnement
2. Certificats SSL
3. Reverse proxy (Nginx)
4. Monitoring et alertes

### Q: Quels sont les prérequis serveur ?
**R:** 
- **CPU** : 4 cores minimum
- **RAM** : 8 GB minimum
- **Stockage** : 50 GB SSD
- **Réseau** : Connexion stable
- **OS** : Ubuntu 20.04+ ou CentOS 8+

### Q: Comment configurer la haute disponibilité ?
**R:** 
- Load balancer (HAProxy/Nginx)
- Cluster PostgreSQL
- Redis Sentinel
- Réplication multi-zone

## 🆘 Support et Aide

### Q: Où trouver de l'aide supplémentaire ?
**R:** 
- **Documentation** : Ce wiki complet
- **Issues GitHub** : Problèmes techniques
- **Email** : support@polytech-sorbonne.fr
- **Discord** : Communauté développeurs

### Q: Comment signaler un bug ?
**R:** 
1. Ouvrez un ticket sur [GitHub Issues](https://github.com/Adr44mo/Stage-Chatbot-Polytech/issues)
2. Incluez :
   - Description détaillée
   - Steps to reproduce
   - Screenshots si pertinent
   - Logs d'erreur

### Q: Comment contribuer au projet ?
**R:** Consultez le guide [Contribution](Contribution) :
1. Fork du repository
2. Créez une branche feature
3. Implémentez vos changements
4. Soumettez une Pull Request

## 🔮 Fonctionnalités Futures

### Q: Quelles sont les prochaines fonctionnalités ?
**R:** Roadmap prévue :
- ✅ Chat vocal
- ✅ Intégration Microsoft Teams
- ✅ API mobile
- ✅ Multilingue avancé
- ✅ Plugins personnalisés

### Q: Comment suggérer une fonctionnalité ?
**R:** 
1. Ouvrez une "Feature Request" sur GitHub
2. Participez aux discussions communautaires
3. Contactez l'équipe de développement

## 📞 Contact Rapide

### Support Technique
- **Email** : tech-support@polytech-sorbonne.fr
- **Discord** : [Serveur Polytech Dev](https://discord.gg/polytech)
- **GitHub** : [Issues & Discussions](https://github.com/Adr44mo/Stage-Chatbot-Polytech)

### Équipe Projet
- **Chef de projet** : contact@polytech-sorbonne.fr
- **Développement** : dev-team@polytech-sorbonne.fr
- **Administration** : admin@polytech-sorbonne.fr

---

*Cette FAQ est mise à jour régulièrement. Pour des questions spécifiques non couvertes ici, n'hésitez pas à [nous contacter](Contact).*
