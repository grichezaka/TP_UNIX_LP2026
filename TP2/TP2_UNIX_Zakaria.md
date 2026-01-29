
### 1.1 Connexion SSH root / Vérification du service

#### Vérification de l’installation de SSH

Commande utilisée :apt search openssh-server

Résultat obtenu:
openssh-server/stable,now 1:10.0p1-7 arm64 [installed,automatic]
secure shell (SSH) server, for secure access from remote machines

Explication:
Le paquet `openssh-server` est déjà installé sur la machine.
Cela signifie que le serveur SSH est présent et peut accepter des connexions entrantes.


#### Vérification de l’état du service SSH

Commande utilisée : systemctl status ssh

Résultat:

ssh.service - OpenBSD Secure Shell server
Loaded: loaded (/usr/lib/systemd/system/ssh.service; enabled)
Active: active (running)

Explication:

Le service SSH est activé au démarrage et en cours d’exécution

Le démon `sshd` fonctionne correctement et écoute sur le port SSH par défaut (22).


### 1.2 Authentification par clé – Génération de clés

#### Génération d’un couple de clés SSH

Commande: ssh-keygen -t ed25519

Résultat:
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/zakaria/.ssh/id_ed25519):

La clé est enregistrée à l’emplacement par défaut :

/home/zakaria/.ssh/id_ed25519
/home/zakaria/.ssh/id_ed25519.pub

Explication:

 `id_ed25519` : clé privée 
 `id_ed25519.pub` : clé publique-

### 1.3 Authentification par clé – Connexion au serveur

Commande utilisée: ssh zakaria@localhost

Premier message affiché :

The authenticity of host 'localhost (::1)' can't be established.
Are you sure you want to continue connecting (yes/no)?

Puis demande du mot de passe :
zakaria@localhost's password:

Connexion réussie :
Linux LP2026 6.12.63+deb13-arm64
Debian GNU/Linux


Explication:

Le serveur SSH fonctionne correctement
La machine accepte les connexions SSH
Le mécanisme d’authentification est opérationnel

Cette connexion valide le bon fonctionnement du service SSH avant sécurisation avancée.

---

### 1.4 Authentification par clé depuis la machine hôte
 
pour cette partie :

La commande et le principe ont été compris et identifiés, mais la connexion directe depuis l’hôte n’a pas été validée à cause de la configuration réseau de la VM.

## 1.5 Sécurisation de l’accès SSH

## Principe de sécurisation

Pour éviter les attaques par **brute-force SSH**, il est recommandé de :

désactiver l’authentification par mot de passe
autoriser uniquement l’authentification par clé

Paramètres concernés dans `/etc/ssh/sshd_config` :

PermitRootLogin prohibit-password
PasswordAuthentication no

Explication:

`PermitRootLogin prohibit-password`
  → root peut se connecter **uniquement par clé**
`PasswordAuthentication no`
  → les mots de passe sont refusés

## Attaques par brute-force SSH

Une attaque par brute-force SSH consiste à :

-tester automatiquement des milliers de mots de passe
-cibler en priorité le compte `root`
-exploiter des mots de passe faibles ou réutilisés


## Autres méthodes de protection

Plusieurs solutions existent :
- utiliser des clés SSH
-interdire la connexion directe de root
-créer des utilisateurs non privilégiés
-changer le port SSH
-utiliser des outils comme **fail2ban**
-filtrer les connexions via un pare-feu
-

## Conclusion

Cette partie du TP a permis de vérifier l’installation et le fonctionnement du service SSH et de comprendre le rôle du démon `sshd` ainsi de générer un couple de clés SSH et de tester une connexion SSH fonctionnelle et de comprendre les principes de sécurisation contre les attaques par brute-force

## Sources

-man ssh
-man sshd
-man sshd_config
-Documentation Debian officiell
