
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

2 – Processus
2.1 Étude des processus UNIX

Pour afficher tous les processus avec les informations demandées, j’ai utilisé la commande suivante :

ps -eo user,pid,%cpu,%mem,stat,lstart,time,command

L’information TIME correspond au temps total d’utilisation du processeur par le processus depuis son lancement.
Ce n’est pas le temps réel écoulé, mais uniquement le temps pendant lequel le processus a réellement utilisé le CPU.

##Pour trouver le processus qui utilise le plus le processeur, j’ai utilisé la commande suivante :

ps -eo pid,comm,%cpu --sort=-%cpu | head


Résultat obtenu :

PID   COMMAND          %CPU
1278  x-www-browser     7.6
1472  Isolated Web Co   7.6
756   Xorg              2.9
1264  mousepad          0.6


Le processus ayant le plus utilisé le processeur est x-www-browser, avec environ 7,6 % du CPU.

##Pour connaître le premier processus lancé après le démarrage, j’ai utilisé la commande :

ps -p 1 -o pid,comm,lstart


Résultat obtenu :

PID COMMAND  STARTED
1   systemd  Sat Feb 7 14:52:50 2026


Le premier processus lancé après le démarrage du système est le processus PID 1, appelé systemd.
Il a été lancé le 7 février 2026 à 14:52:50.

## Pour connaître l’heure de démarrage de la machine on uilise la commande who -b

Et la commande permettant de connaître le temps depuis lequel le serveur fonctionne est uptime

##Pour établir le nombre approximatif de processus créés depuis le démarrage du système, j’ai utilisé la commande ps -e --no-headers | wc -l

##Pour afficher le PID et le PPID des processus, j’ai utilisé la commande ps -eo pid,ppid,comm

##Pour afficher les informations du processus courant, j’ai utilisé la commande ps -o pid,ppid,comm -p $$
Résultat obtenu :

PID   PPID  COMMAND
1630  1624  bash
 
On voit que le processus courant est bash avec le PID 1630 et qu’il a pour processus père le PID 1624.

##Pour visualiser l’arborescence des processus, j’ai installé l’outil pstree puis j’ai lancé pstree -p cette commande affiche les processus sous forme d’arbre, ce qui permet de voir facilement les relations entre les processus pères et fils.

Dans top, la touche ? permet d’afficher un résumé de l’aide et la liste des raccourcis clavier disponibles.

Pour afficher la liste des processus triée par occupation mémoire décroissante j’ai utilisé la touche suivante :

Maj + M

le processus le plus gourmand sur la machine est x-www-browser

Dans la commande top, les commandes interactives suivantes permettent :

Passer l’affichage en couleur : z
Mettre en avant la colonne de tri : x
Changer la colonne de tri : O 

J’ai ensuite testé la commande htop qui est une version plus avancée de top
htop propose une interface plus lisible avec des couleurs une utilisation possible de la souris et une gestion plus simple des processus

Exercice 2

#!/bin/sh : indique que le script doit être exécuté avec le shell sh.

while true; do ... done : boucle infinie, le script tourne sans s’arrêter tant qu’on ne le stoppe pas.

sleep 1 : pause de 1 seconde entre chaque affichage.

echo -n 'date ' : affiche le texte sans retour à la ligne (-n).

date +%T : affiche l’heure au format HH:MM:SS.

Dans date-toto.sh :

date --date '5 hour ago' +%T : affiche l’heure correspondant à il y a 5 heures.

## Conclusion

Cette partie du TP a permis de vérifier l’installation et le fonctionnement du service SSH et de comprendre le rôle du démon `sshd` ainsi de générer un couple de clés SSH et de tester une connexion SSH fonctionnelle et de comprendre les principes de sécurisation contre les attaques par brute-force

##3

Différence entre cat et tee

cat lit un fichier ou une entrée standard et affiche son contenu sur la sortie standard.

tee lit l’entrée standard, l’affiche à l’écran et l’écrit en même temps dans un fichier.

Explication des commandes

ls | cat

Cette commande affiche la liste des fichiers du répertoire courant.

ls -l | cat > liste

Cette commande liste les fichiers du répertoire courant avec le détail (-l) et redirige le résultat vers le fichier liste.

ls -l | tee liste

Cette commande affiche la liste détaillée des fichiers à l’écran et écrit le même résultat dans le fichier liste

ls -l | tee liste | wc -l

Cette commande :

    affiche la liste détaillée des fichiers,

    enregistre cette liste dans le fichier liste,

    puis compte le nombre de lignes affichées grâce à wc -l.

5

La commande systemctl status rsyslog indique que le service rsyslog est actif et en cours d’exécution.
Le démon de journalisation rsyslogd possède le PID 2886, visible à l’aide de la commande ps -ef | grep rsyslog.
Le service est donc correctement installé et fonctionne normalement sur le système.

/etc/logrotate.conf

sert à gérer la rotation des fichiers de logs.
Il permet de :

*limiter la taille des fichiers de logs
S
*archiver les anciens logs

*compresser ou supprimer automatiquement les logs anciens

La commande suivante affiche les messages du noyau Linux :

dmesg

Elle permet notamment d’identifier :

le modèle du processeur détecté par le noyau

les cartes réseaux reconnues au démarrage du système

## Sources

-man ssh
-man sshd
-man sshd_config
-Documentation Debian officiell
