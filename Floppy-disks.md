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

### Notes

* For 3.5 inches floppy disks, there are 80 tracks
* For double density floppy disks, the sector size is 256 bytes. However only 255 bytes are in use, see http://www.logicielsmoto.com/phpBB/viewtopic.php?t=645&p=7250#p7136

> Fool-Duplex, 2021-06-14
>
> Sur les machines de première génération (T9000, TO7, TO7/70 et MO5), il n'y avait pas de double densité. Le lecteur officiel était le CD90'015 et les secteurs faisaient 128 octets. Et étant donné que Microsoft Basic 1.0 était le système d'exploitation de facto, il n'y avait aucun problème.
>
> Puis est arrivé le lecteur CD90-640 ("Enfin un vrai lecteur de disquette chez Thomson !" titrait je ne sais plus quel magazine) : 5"1/4 double densité.
>
> Mais personne ne savait vraiment gérer ce lecteur. Est arrivé au même moment le BASIC 128 pour TO7/70, sensé résoudre ce problème et tant d'autres (16 couleurs, DOS intégré, gestion de l'extension RAM). Le nouveau standard. BASIC 128 a été au début encensé, puis les gens se sont rendu compte que tout n'était pas rose (par exemple, performances catastrophiques avec le QDD, 4 fois plus lent que sous Basic 1.0).
>
> Et c'est bien la limitation du BASIC aux chaînes de caractère de 255 octets qui a entraîné ce choix malheureux de secteur bancal ! Que faire : modifier toute la mécanique des chaînes de caractère, quitte à rendre le BASIC 128 incompatible avec le BASIC 1.0, ou mettre discrètement sous le tapis ce très gênant 256ème caractère ?
>
> C'est le second choix qui a été retenu. En vérité, ça semblait plutôt une bonne idée sur le moment.
>
> BASIC 128 a ensuite été intégré au TO9. Et l'idée d'extra-moniteur date de la même époque. Et plus possible de faire marche arrière, pas vraiment besoin non plus ...
>
> Par contre, ceux qui avaient des MO, Tintin ! Thomson a bricolé un DOS Basic v1.1 vite fait qui est compatible, mais c'est tout. De toute manière, qui possédait un lecteur de disquette sur MO, hein, c'était la branche pour les pauvres (c'est-à-dire moi !)
>
> En lisant certaines docs en détail, on s'aperçoit que Thomson a vraiment bricolé sur ce coup-là. Par exemple, la ROM contrôleur du CD90-640 a une liste de logiciels MEMO7 simple densité pour pouvoir les reconnaitre en cas de pépin. Une bonne grosse verrue. La page 8 du manuel utilisateur du lecteur en fait état !

* As stated in the foot note in the previous excerpt, the BAT (Block Allocation Table) is stored starting at index 1 in the sector data. However, blocks are still identified starting from 0.