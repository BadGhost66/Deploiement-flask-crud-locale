# Procédure de déploiement

Le déploiement de l'application Flask sur Ubuntu Server
a été réalisé selon les étapes suivantes :

1. [Préparation de la machine virtuelle Ubuntu Server](images/prepa_vm.png)
2. [Installation de Python et des dépendances nécessaires](images/inst_dep.png)
3. [Installation et configuration de MySQL](images/conf_bd.png)
4. [Transfert du code source sur le serveur](images/clonage_proj.png)
5. [Creation de certificat auto-signé pour HTTPS](images/generer_certificat_et_paire_cle.png)
6. [Démarrage de l'application Flask](images/lancement_app.png)
7. [Vérification de l'accessibilité de l'application](images/acces_app.png)
8. [Tests des fonctionnalités CRUD](test_validation.md)


### Configuration HTTPS avec un certificat auto-signé

Afin de sécuriser les communications entre le navigateur et l'application Flask, nous avons configuré HTTPS à l'aide d'un certificat SSL/TLS auto-signé, généré avec OpenSSL.
La configuration s'est déroulée en plusieurs étapes :
1. **Génération du certificat :** utilisation d'OpenSSL pour créer une clé privée (`server.key`) et un certificat numérique (`server.crt`) valable 365 jours. Le certificat contient l'adresse IP de la VM (`192.168.11.139`) dans son extension SAN (*Subject Alternative Name*), afin que le navigateur puisse vérifier l'identité du serveur lors de la connexion.
2. **Protection de la clé privée :** modification des permissions du fichier `server.key` afin de limiter son accès aux utilisateurs autorisés.
3. **Configuration de Flask :** modification du fichier `app.py` pour intégrer le paramètre `ssl_context`, qui indique à Flask le chemin du certificat et celui de la clé privée nécessaires à l'établissement des connexions TLS.
4. **Redémarrage de l'application :** arrêt du serveur Flask, puis relancement de l'application pour prendre en compte la nouvelle configuration HTTPS.
Après cette configuration, l'application est accessible via HTTPS à l'adresse : 
`https://192.168.11.139:5000`

Cette procédure a permis de déployer l'application
et de vérifier son fonctionnement dans
l'environnement Linux.