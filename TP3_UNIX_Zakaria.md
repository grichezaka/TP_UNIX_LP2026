# Compte rendu TP3 – Shell Bash

Nom : Zakaria 
Formation : LP LPW 2026 
TP : Shell Bash

##Exercice : Lister les utilisateurs

Script utilisé
#!/bin/bash

cut -d: -f1,3 /etc/passwd | while IFS=: read login uid
do
    if [ "$uid" -gt 100 ]; then
        echo "$login"
    fi
done
Commande utilisée pour tester
./users_cut.sh
Résultat obtenu
nobody
systemd-network
systemd-timesync
messagebus
sshd
zakaria
avahi
usbmux
pulse
lightdm
saned
polkitd
rtkit
colord
Explication

Le script lit le fichier /etc/passwd, qui contient les informations sur les utilisateurs du système.

La commande cut est utilisée pour récupérer uniquement deux champs :

le login de l’utilisateur

l’UID

Ces deux champs sont séparés par le caractère : dans le fichier /etc/passwd.

La boucle while permet ensuite de lire chaque ligne et de récupérer le login et l’UID dans deux variables.

Une condition if vérifie si l’UID est supérieur à 100.
Si c’est le cas, le script affiche le login correspondant.

Cela permet d’obtenir la liste des utilisateurs ayant un UID supérieur à 100.


##Exercice : Lister les utilisateurs avec awk

Script utilisé
#!/bin/bash

awk -F: '$3 > 100 { print $1 }' /etc/passwd
Commande utilisée pour tester
./users_awk.sh
Résultat obtenu
nobody
systemd-network
systemd-timesync
messagebus
sshd
zakaria
avahi
usbmux
pulse
lightdm
saned
polkitd
rtkit
colord
Explication

Le fichier /etc/passwd contient les informations sur les utilisateurs du système.
Chaque ligne est composée de plusieurs champs séparés par le caractère :.

La commande awk permet de lire chaque ligne et de travailler directement sur les champs.

-F: indique que le séparateur de champs est :

$3 correspond au champ contenant l’UID

$1 correspond au login de l’utilisateur

La condition $3 > 100 permet de sélectionner uniquement les utilisateurs ayant un UID supérieur à 100, puis print $1 affiche leur login.


##Exercice : Vérifier si un utilisateur existe

Script utilisé
#!/bin/bash

if [ $# -ne 1 ]; then
    exit 1
fi

if id "$1" >/dev/null 2>&1; then
    id -u "$1"
fi
Commande utilisée pour tester
./check_user.sh zakaria
Résultat obtenu
1000
Explication

Le script commence par vérifier que l’utilisateur a bien fourni un seul paramètre.
Si ce n’est pas le cas, le script s’arrête.

Ensuite, la commande id est utilisée pour vérifier si l’utilisateur existe sur le système.
La sortie de la commande est redirigée vers /dev/null afin de ne pas afficher de message dans le terminal.

Si l’utilisateur existe, la commande id -u permet d’afficher son UID (identifiant utilisateur).
Si l’utilisateur n’existe pas, le script n’affiche rien.

##Exercice : Lecture au clavier

Commandes utilisées
echo -n "Entrer votre nom: "
read nom
echo "Votre nom est $nom"
Résultat obtenu
Entrer votre nom: zakaria
Votre nom est zakaria
Explication

La commande echo -n permet d’afficher un message sans passer à la ligne suivante.

La commande read permet de lire ce que l’utilisateur tape au clavier et de stocker cette valeur dans une variable.
Dans ce cas, la valeur est stockée dans la variable nom.

Ensuite, la dernière commande echo permet d’afficher le contenu de la variable avec $nom.


##Test de la commande file

La commande file permet d’obtenir des informations sur le type d’un fichier.

Commande utilisée
file /etc/passwd
Résultat obtenu
/etc/passwd: ASCII text
Explication

La commande file analyse le contenu d’un fichier afin de déterminer son type.
Dans ce cas, le fichier /etc/passwd est identifié comme un fichier texte au format ASCII.

Le fichier /etc/passwd contient les informations sur les utilisateurs du système.


##Test de la commande more

La commande more permet d’afficher le contenu d’un fichier texte page par page dans le terminal.

Commande utilisée
more /etc/passwd
Résultat

Le contenu du fichier /etc/passwd s’affiche dans le terminal avec l’indication :

--More--

Cela signifie que le fichier est affiché progressivement.

Utilisation des touches

q : quitter le programme

Entrée : avancer d’une ligne

Espace : avancer d’une page

b : revenir à la page précédente

/mot : rechercher un mot dans le fichier

n : aller à l’occurrence suivante

La commande more est donc utile pour lire de longs fichiers texte directement dans le terminal.

##Exercice : visualiser les fichiers texte d’un répertoire

Script utilisé
#!/bin/bash

if [ $# -ne 1 ]; then
    echo "Erreur : vous devez fournir un répertoire."
    exit 1
fi

DIR=$1

if [ ! -d "$DIR" ]; then
    echo "Erreur : $DIR n'est pas un répertoire valide."
    exit 1
fi

for f in "$DIR"/*
do
    if [ -f "$f" ]; then
        if file "$f" | grep -q "text"; then
            echo "Voulez-vous visualiser le fichier $f ? (o/n)"
            read rep
            if [ "$rep" = "o" ]; then
                more "$f"
            fi
        fi
    fi
done
Commande utilisée pour tester
./view_texts.sh .
Résultat obtenu
Voulez-vous visualiser le fichier ./analyse.sh ? (o/n)
Explication

Le script parcourt les fichiers du répertoire passé en argument grâce à une boucle for.
Pour chaque fichier, la commande file est utilisée afin de déterminer s’il s’agit d’un fichier texte.

Si c’est le cas, le script demande à l’utilisateur s’il souhaite visualiser le fichier.
La commande read permet de récupérer la réponse de l’utilisateur.

Si la réponse est o, le fichier est affiché page par page avec la commande more.

##Exercice : Appréciation

Script utilisé
#!/bin/bash

while true
do
    echo "Entrez une note (ou q pour quitter): "
    read note

    if [ "$note" = "q" ]; then
        break
    fi

    if [ "$note" -ge 16 ]; then
        echo "Très bien"
    elif [ "$note" -ge 14 ]; then
        echo "Bien"
    elif [ "$note" -ge 12 ]; then
        echo "Assez bien"
    elif [ "$note" -ge 10 ]; then
        echo "Moyen"
    else
        echo "Insuffisant"
    fi
done
Commande utilisée pour tester
./appreciation.sh
Résultat obtenu
Entrez une note (ou q pour quitter):
17
Très bien
Entrez une note (ou q pour quitter):
q
Explication

Le script utilise une boucle while true afin de répéter la demande de saisie d’une note.
La commande read permet de récupérer la valeur saisie par l’utilisateur.

Si l’utilisateur tape q, le script quitte la boucle grâce à la commande break.

Ensuite, une série de conditions if / elif permet de vérifier la valeur de la note et d’afficher l’appréciation correspondante
