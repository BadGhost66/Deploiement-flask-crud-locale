[Voir le Schemas de l'architecture](images/architecture.png)

**Fonctionnement**
- L'utilisateur saisit l'adresse de l'application dans son navigateur.
- Le navigateur envoie une requête HTTPS au serveur qui héberge Flask.
- Flask traite la requête et exécute la logique correspondante.
- Si l'opération nécessite des données, Flask communique avec MySQL.
- MySQL exécute les requêtes SQL nécessaires.
- Flask prépare la réponse et la renvoie au navigateur.

## 🖥️ Environnement du laboratoire

### Système d'exploitation
- **Hôte** : Ubuntu Desktop 24.04 LTS 
- **VM** : Ubuntu Server 24.10 LTS

### Virtualisation
- **Logiciel** : VirtualBox 7.x
- **Mode réseau** : Accès par pont (Bridged Adapter)

### Configuration de la VM
- **RAM** : 4048 Mo
- **vCPU** : 3
- **Disque** : 25 Go (VDI dynamique)

### Réseau
- **IP de la VM** : 192.168.11.103
- **Port Flask** : 5000 (écoute sur 0.0.0.0)
- **Port MySQL** : 3306 (écoute sur localhost uniquement)
- **Pare-feu** : port 5000 autorisé

### Base de données
- **SGBD** : MySQL Server 8.0
- **Base** : flask_crud
- **Utilisateur** : flask 
- **Emplacement** : /var/lib/mysql/

### Outils
- Vs code + Remote ssh
- Git 