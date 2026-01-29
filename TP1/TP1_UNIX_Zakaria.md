##TP 01 – Installation de Debian 

##Introduction

Ce TP a pour objectif d'installer un système Debianminimal dans une machine virtuelle et de vérifier son bon fonctionnement à l'aide de commande d'administration sysytème

#1. Identification du système 

Distribution et version du système 

Commande : cat /etc/os-release 
 

Résultat : 

PRETTY_NAME="Debian GNU/Linux 13 (trixie)" 
VERSION_ID="13" 
VERSION_CODENAME=trixie 
DEBIAN_VERSION_FULL=13.3 
 
Explication : 
Cette commande permet d’identifier précisément la distribution Linux installée ainsi que sa version. 
Le système utilisé est Debian GNU/Linux 13, nom de code trixie. 

 

Version du noyau Linux 

Commande : uname -r 
 

Résultat : 

6.12.63+deb13-arm64 
 
Explication : 
Cette commande affiche la version du noyau Linux actuellement utilisé par le système. 

 

Architecture du système 

Commande : uname -m 
 

Résultat : 

aarch64 
 
Explication : 
Cette commande indique l’architecture matérielle du système. 
Ici, le système fonctionne sur une architecture ARM 64 bits. 

 

Nom de la machine 

Commande : hostname 
 

Résultat : 

LP2026 
 
Explication : 
Le hostname correspond au nom de la machine sur le réseau. 

 

Utilisateur connecté 

Commande : whoami 
 

Résultat : zakaria 
 

Explication : 
Cette commande affiche le nom de l’utilisateur actuellement connecté au système. 

 

#2. État de l’installation 

Nombre de paquets installés 

Commande : dpkg -l | wc -l 
 

Résultat : 

1022 
 
Explication : 
Cette commande permet de compter le nombre total de paquets installés sur le système,une installation minimale Debian serveur devait contenir environ 300 paquets.
Cependant, après l’installation initiale, un environnement graphique ainsi que des outils supplémentaires ont été ajoutés volontairement.
Cela explique le nombre plus élevé de paquets installés observé sur le système.
Ce résultat reste donc cohérent avec la configuration actuelle de la machine.
 

 

Utilisation de l’espace disque 

Commande : df -h 
 

Résultat : 

/dev/sda3 : 18G dont 3.2G utilisés (19%) 
 
Explication : 
Cette commande affiche l’utilisation de l’espace disque. 
La partition racine utilise peu d’espace, ce qui montre que l’installation reste relativement légère. 

 

Locale du système 

Commande : echo $LANG 
 

Résultat : 

en_US.UTF-8 
 
Explication : 
Cette commande affiche la langue et les paramètres régionaux du système, 
Ici le système est configuré en anglais. 

 

Configuration réseau 

Commande : ip a 
 

Résultat : 

Adresse IP : 10.0.2.15 
 
Explication : 
Cette commande affiche les interfaces réseau et leurs adresses IP. 
La machine virtuelle possède une adresse IP privée attribuée par VirtualBox. 

 

Service SSH 

Commande : systemctl status ssh 
 

Fichier des mots de passeRésultat : 

Active: active (running) 
 
Explication : 
Le service SSH est actif et fonctionne correctement, permettant l’administration à distance de la machine. 


Domaine de la machine

Commande : hostname -d


Résultat :

myguest.virtualbox.org


Explication :
Cette commande affiche le nom de domaine associé à la machine.
Dans le cas d’une machine virtuelle VirtualBox, un domaine par défaut
(myguest.virtualbox.org) est automatiquement attribué.

Vérification des dépôts APT

Commande : cat /etc/apt/sources.list | grep -v -E '^#|^$'


Résultat :

deb http://deb.debian.org/debian/ trixie main
deb-src http://deb.debian.org/debian/ trixie main
deb http://security.debian.org/debian-security trixie-security main
deb-src http://security.debian.org/debian-security trixie-security main
deb http://deb.debian.org/debian/ trixie-updates main
deb-src http://deb.debian.org/debian/ trixie-updates main



Explication :
Cette commande permet d’afficher les dépôts APT configurés sur le système,
en supprimant les lignes de commentaires et les lignes vides.
On constate que les dépôts officiels Debian (trixie, security et updates)
sont correctement configurés.

Comptes utilisateurs

Commande : cat /etc/passwd | grep -vE 'nologin|sync'

Résultat :

root:x:0:0:root:/root:/bin/bash
zakaria:x:1000:1000:zakaria:/home/zakaria:/bin/bash



Explication :
Le fichier /etc/passwd contient la liste des comptes utilisateurs du système.
Cette commande affiche uniquement les comptes capables de se connecter
(interpréteur de commandes actif).
On observe la présence du compte root et du compte utilisateur zakaria.

Fichier des mots de passe

Commande :sudo cat /etc/shadow | grep -vE ':\*:|:!\*:'



Résultat :

root:$y$j9T$...
zakaria:$y$j9T$...



Explication :
Le fichier /etc/shadow stocke les mots de passe chiffrés des utilisateurs.
L’accès est restreint à l’utilisateur root pour des raisons de sécurité.
Cette commande affiche les comptes disposant d’un mot de passe actif.

Table de partitions

Commande : sudo /usr/sbin/fdisk -l

Résultat :

Disk /dev/sda: 20 GiB
/dev/sda1 : 16M   Linux filesystem
/dev/sda2 : 967M  EFI System
/dev/sda3 : 18G   Linux filesystem
/dev/sda4 : 1G    Linux swap



Explication :
Cette commande affiche la table de partition du disque.
Elle permet de visualiser la structure du disque, les tailles
et le rôle de chaque partition.

Explication détaillée de df -h

Commande : sudo /usr/sbin/fdisk -l

Explication :
La commande df -h affiche l’utilisation de l’espace disque sur chaque
partition montée, avec des tailles lisibles (Go, Mo).
Elle permet de vérifier que l’installation du système est légère
et conforme aux attentes du TP.

##3 Aller plus loin

3.1 Installation automatique (preseed)


Réponse :
Le mécanisme preseed permet d’automatiser complètement l’installation de Debian.
Il consiste à fournir à l’installateur un fichier de réponses contenant à l’avance les choix habituellement demandés à l’utilisateur (langue, clavier, partitionnement, réseau, comptes, paquets à installer, etc.).

Grâce à preseed, il est possible d’installer rapidement et de manière identique un grand nombre de machines sans intervention humaine.
Cette méthode est très utilisée en entreprise et dans les centres de données pour déployer des serveurs de façon fiable et reproductible.


3.2 Rescue mode

Question : J’ai oublié mon mot de passe root, comment faire pour le changer ?

Réponse :
Le rescue mode (mode de secours) permet de réparer un système Debian lorsqu’il ne démarre plus correctement ou lorsque l’accès administrateur est perdu.

Pour changer le mot de passe root :

-Démarrer la machine sur l’ISO d’installation Debian

-Choisir Rescue mode

-Monter la partition racine du système

-Accéder à un shell avec les droits administrateur

-Utiliser la commande passwd root pour définir un nouveau mot de passe

3.3 Redimensionnement de partition

Réponse :
Il est possible de redimensionner une partition sans réinstaller le système en utilisant un outil externe comme GParted.

La méthode classique consiste à :

-démarrer la machine sur un Live CD/USB

-démonter les partitions utilisées

-redimensionner la partition souhaitée à l’aide de GParted

-redémarrer sur le système installé

3.4 Proxy


Réponse :
Dans certains environnements l’accès à Internet passe par un proxy.
Dans notre cas le proxy utilisé est :

proxy.ufr-info-p6.jussieu.fr
port 3128

Pour rendre les outils en ligne de commande fonctionnels il est possible de définir les variables d’environnement dans /etc/profile

export http_proxy="http://proxy.ufr-info-p6.jussieu.fr:3128"
export https_proxy="http://proxy.ufr-info-p6.jussieu.fr:3128"
export RSYNC_PROXY="proxy.ufr-info-p6.jussieu.fr:3128"
export ftp_proxy="http://proxy.ufr-info-p6.jussieu.fr:3128"

##Conclusion

Ce TP m'a permis de découvrir l'installation de Debian et les principales commandes permettant d'identifiet et de vérifier l'état d'un système linux
## Sources
-Documentation officielle Debian : https://www.debian.org/doc/
-Pages de manuel Linux
-Sujet du TP











