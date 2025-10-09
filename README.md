Rapport Admin

Exercice 1:

1. Création d'un fichier log:

touch log.txt création fichier vide
/etc > log.txt indique l'intérieur du fichier 

![preuve](https://i.ibb.co/kVr4FF89/Exercice-1-11.png)


2. Ajouter les 10 dernière ligen du fichier /var/log/syslog

sudo tail /var/log/syslog >> log.txt

![preuve](https://i.ibb.co/hJrR0TfW/Exercice-1-2.png)
![preuve](https://i.ibb.co/5W4Gk4cX/Exercice-1-22.png)


3. Afficher les lignes avec <error>

grep 'error' log.txt

![preuve](https://i.ibb.co/VYBXdZbS/Exercice-1-3.png)


Exercice 2:

1. Créer un fichier secret.txt

touch secret.txt

2. mettre les permission pour que seulement le propriétaire puisse lire et écrire

chmod u+rwx

![preuve](https://i.ibb.co/Rpbzbs6M/Exercice-2.png)


Exercice 3: 