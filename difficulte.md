# Problèmes rencontrés et solutions


### Difficulté 1 
--> L'application n'était plus accessible après une mise en veille

### Symptôme

Avant la mise en veille du PC hôte, l'application Flask était accessible 
depuis le navigateur du Desktop à l'adresse :

    http://127.0.0.1:5000

Après la mise en veille du PC puis sa réactivation, la même adresse ne 
répondait plus : le navigateur chargeait indéfiniment, sans jamais afficher 
la page ni renvoyer d'erreur.

Pourtant :
- La VM était toujours démarrée dans VirtualBox.
- Le mode réseau était toujours en "Accès par pont".
- Flask tournait bien dans la VM (vérifié via `ps aux | grep flask`).
- `curl http://127.0.0.1:5000` depuis la VM renvoyait bien le HTML.
- `curl http://192.168.11.103:5000` depuis le Desktop renvoyait bien `HTTP 200 OK`.

### Fausse piste

Une première hypothèse a été de suspecter :
- Un changement de configuration réseau de VirtualBox.
- La perte d'une règle de redirection de port.
- Un problème de cache du navigateur ou de VPN.

Ces pistes ont été écartées :
- Le mode "Accès par pont" ne propose **pas** de redirection de port (le bouton 
  "Avancé" n'existe pas dans ce mode).
- La configuration VirtualBox n'avait pas changé.
- Le VPN et le cache du navigateur n'étaient pas en cause (le test `curl` 
  fonctionnait depuis le Desktop).

### Cause réelle

Le problème venait du **tunnel SSH automatique de VS Code Remote-SSH**.

Lorsqu'on est connecté à une VM via Remote-SSH, VS Code détecte les ports 
écoutés dans la VM et propose de les rediriger automatiquement vers la machine 
hôte. Cette redirection est visible dans l'onglet **"Ports"** de VS Code.

Dans notre cas, VS Code avait créé automatiquement une redirection :

    Port 5000  →  Forwarded Address : 127.0.0.1:5000  →  Origin : Auto Forwarded

C'est **cette redirection** qui permettait à `http://127.0.0.1:5000` (sur le 
Desktop) d'atteindre l'application Flask (dans la VM).

Lors de la mise en veille du PC :
1. La connexion SSH entre VS Code et la VM a été interrompue.
2. Le tunnel SSH est tombé avec la connexion.
3. La redirection `127.0.0.1:5000` a cessé de fonctionner.
4. Après reconnexion, VS Code a bien recréé la ligne dans l'onglet "Ports", 
   mais le champ `Running Process` restait vide : le tunnel était déclaré 
   mais pas réellement actif.

### Solution

Deux solutions possibles :

**Solution A — Utiliser directement l'IP de la VM (recommandée)**

En mode "Accès par pont", la VM possède sa propre adresse IP sur le réseau local. 
L'application est accessible sans passer par le tunnel VS Code :

    http://192.168.11.103:5000

Cette adresse :
- Ne dépend pas de VS Code Remote-SSH.
- Ne dépend pas de la stabilité de la connexion SSH.
- Fonctionne tant que Flask écoute sur `0.0.0.0:5000`.

**Solution B — Rétablir le tunnel VS Code**

Dans l'onglet "Ports" de VS Code :
1. Faire un clic droit sur la ligne du port 5000.
2. Choisir "Stop Forwarding Port".
3. Puis "Forward Port" et saisir `5000`.
4. Vérifier que `Running Process` affiche bien `python`.

Si le tunnel ne se rétablit pas, fermer complètement VS Code et le rouvrir.

### Leçon retenue

- **Le tunnel SSH de VS Code Remote-SSH est pratique mais fragile** : il ne 
  survit pas à une mise en veille du PC hôte.
- **En mode "Accès par pont", il est préférable d'utiliser directement l'IP 
  de la VM** plutôt que `127.0.0.1`, car cela évite toute dépendance à VS Code.
- **`curl` est un outil de diagnostic précieux** : il a permis de prouver que 
  l'application répondait bien, et donc d'écarter les hypothèses liées à Flask, 
  MySQL ou VirtualBox.


### Difficultée 2

--> L'application n'était plus accessible après redemarrage du serveur 

Apres redemarrage du serveur l'application n'etait plus accessible. et les commande de diagnostique on montrer que l'application existe toujours mais n'est plus active. 
### Nous avons donc compris qu'il faut un  Démarrage manuel de l'application après un redémarrage du serveur

L'application Flask utilise un environnement virtuel Python (`.venv`) dans lequel sont installées ses dépendances. Après chaque redémarrage du serveur, cet environnement doit être activé avant de lancer l'application. Pour cela, il faut accéder au répertoire du projet, exécuter la commande `source .venv/bin/activate`, puis démarrer l'application avec `python app.py`.

Sans l'activation préalable de l'environnement virtuel, Python risque de ne pas trouver les bibliothèques nécessaires au fonctionnement de l'application. Une fois démarrée, l'application reste accessible tant que le processus Flask fonctionne et que le serveur reste allumé.

## Il est possible de demarrer automatiquement l'application avec systemd
Il permet notamment de lancer automatiquement une application au démarrage du système, de surveiller son processus et de le redémarrer en cas d'échec. donc avec systemd on crèe un service avec ' sudo nano /etc/systemd/system/flask-app.service ' on configure notre service dans le fichier , ensuie on demande a systemd de lire le fichier 'sudo systemctl daemon-reload', et d'activer le demarrage automatique sudo 'systemctl enable flask-app', ensuite on demarre le service 'sudo systemctl start flask-app'