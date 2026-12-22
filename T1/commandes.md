# Vérification de l'environnement MySQL & Workbench

## 1. Informations du service Windows MySQL
- **Nom du SGBDR :** MySQL Server (installé via MySQL Installer)
- **Mode d'exécution :** Service Windows natif (démarrage automatique)
- **Hôte :** 127.0.0.1 (localhost)
- **Port d'écoute :** 3306
- **Utilisateur administrateur :** root
- **Mot de passe configuré :** Configuré lors de l'installation
- **Client d'administration :** MySQL Workbench

## 2. Requête de diagnostic exécutée
```sql
SELECT VERSION();
3. Resultat obtenu
Connexion etablie avec succes depuis MySQL Workbench.
La requete SELECT VERSION(); a ete executee sans erreur.
Le serveur MySQL repond correctement aux requetes SQL.