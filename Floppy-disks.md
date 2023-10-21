# Floppy disk images

## *.fd format

Source : [Transferts Thomson <-> PC](http://dcmoto.free.fr/forum/messages/644139_0.html)

> Les fichiers .fd sont composés de blocs de 256 octets. Chaque bloc contient les données d'un secteur de la disquette. Les secteurs sont ordonnés selon la numérotation logique, commençant par le secteur 1 de la piste 0 de la face 0, et finissant par le secteur 16 de la dernière piste de la disquette. Dans le cas d'une disquette double face, la face 1 est à la suite de la face 0. Par extension, on peut aussi concaténer deux disquettes double face, pour simuler la présence des unités 0 à 3 dans l'émulateur dcmoto. Pour les transferts on utilise uniquement des fichiers .fd simple ou double face. Pour les disquettes 3"1/2 la longueur en octets est 327680 en simple face et 655360 en double face

## *.sd format

Source : [SDDRIVE homepage](http://dcmoto.free.fr/bricolage/sddrive/index.html)

> Il y a deux types de fichiers .sd : les images de disquettes et les fichiers séquentiels.
> * Le premier type (image de disquette) est semblable à un fichier .fd, mais chaque secteur de 256 octets est complété par 256 octets $FF pour former un secteur de 512 octets. De plus il contient toujours quatre faces de disquettes. Sa taille est fixe (2560 Ko).
> * Le deuxième type (fichier séquentiel) n'a pas de structure de fichiers et sa taille est variable. Il est utilisé en particulier pour les applications de streaming (musique et vidéo) et pour la restauration sur les vraies machines de l'état de l'émulateur dcmoto. Il contient généralement un programme de lancement suivi de données. 

## Basic DOS Format

Source : _Le Basic DOS du TO7, TO7-70, et du MO5_ by Christine and François-Marie BLONDEL

![image](https://github.com/sporniket/moto-tools/assets/5870528/e8ed3d36-95d1-4603-9a4d-db40e84794bb)

![image](https://github.com/sporniket/moto-tools/assets/5870528/de1ad6b3-c846-4393-b861-72fe267a6970)

![image](https://github.com/sporniket/moto-tools/assets/5870528/fc0b9640-9b55-4364-af8a-fbfec75be741)
