# Matériel nécessaire
- Carte Arduino UNO <br>
- Carte de type Prototype Shield<br>
- Carte moteur pas à pas A4988<br>
- Moteur NEMA 17 (ici, j'utilise un moteur 1.9 degré)<br>
- Courroie GT2 6mm lg 30cm fermée<br>
- Alimentation 12Vdc pour alimenter le moteur NEMA<br>
- Câble USB compatible de la carte arduino<br>
- Condensateur 100nF <br>
- 3 galets avec roulements à billes intégrés (idem imprimantes 3d)<br>



# Schéma de câblage
Pins de la carte A4988 : <br>
![](https://github.com/AstrAuDobson/Dobson-Camera-Rotator/blob/main/A4988.jpg)

Schéma complet :   <br>
![](https://github.com/AstrAuDobson/Dobson-Camera-Rotator/blob/main/schema_de_cablage.png)

ASTUCE : vous ne savez pas comment votre moteur pas à pas est câblé en interne, suivez ce tuto:<br>
https://www.lesimprimantes3d.fr/forum/topic/6787-tuto-step-by-step-autour-des-moteurs-pas-%C3%A0-pas-part-1/  <br>


# Software
Lien vers le firmware a téléverser sur la carte arduino : <br>
http://www.scopefocus.info/home/rotator/ArduinoRotatorFirmware_ver1008.zip?attredirects=0&d=1 <br>

Veuillez bien vérifier l'attribution des pins avant de téléverser le code : <br>
![](https://github.com/AstrAuDobson/Dobson-Camera-Rotator/blob/main/adaptation_code_arduino.jpg)

Cette opération doit aussi être faite dans le fichier "init" : <br>
![](https://github.com/AstrAuDobson/Dobson-Camera-Rotator/blob/main/adaptation_code_arduino_2.jpg)


<br>
Lien vers le pilote ASCOM à installer sur l'ordinateur: <br>
http://www.scopefocus.info/home/rotator/RotatorASCOMdrvier_ver603c.zip?attredirects=0&d=1 <br>


# Impression 3d

Imprimer les fichiers, ils sont conçus pour pouvoir être imprimés avec une imprimante dont le plateau est de taille  220*200mm, cependant, pour le support, il sera peut-être nécessaire de passer le paramètre "adhérence plateau" à "Aucun". <br>
![](https://github.com/AstrAuDobson/Dobson-Camera-Rotator/blob/main/impression3d.jpg)


# Assemblage Boîtier

Mettre les composants électroniques dans le boîtier
![](https://github.com/AstrAuDobson/Dobson-Camera-Rotator/blob/main/Assemblage_Boitier_01.jpg)


Fermer le boîtier
![](https://github.com/AstrAuDobson/Dobson-Camera-Rotator/blob/main/Assemblage_Boitier_02.jpg)


Equiper le support des galets, du moteur, les vis ne doivent pas être vissées à fond.<br>
Positionner le support sur le télescope et visser la vis de verrouillage à fond <br>
![](https://github.com/AstrAuDobson/Dobson-Camera-Rotator/blob/main/Assemblage_Support_01.jpg)

Positionner la poulie sur l'APN, elle est conçue pour s'emboîter sur la bague T2 avec un adaptateur 2"
![](https://github.com/AstrAuDobson/Dobson-Camera-Rotator/blob/main/Assemblage_Poulie_01.jpg)

Si vous constatez un peu de jeu, retirer la poulie, utiliser un scotch (type scotch de masquage pour peinture) et faite un tour.<br>
Recommencer l'opération jusqu'à ce qu'il n'y ai plus de jeu <br>
![](https://github.com/AstrAuDobson/Dobson-Camera-Rotator/blob/main/Assemblage_Poulie_02.jpg)


Emboîter l'APN dans le support, veiller à ce que la poulie plaque bien puis utiliser les galets de régler la pression pour que la poulie puisse tourner tout en restant plaquée contre le support.<br>
![](https://github.com/AstrAuDobson/Dobson-Camera-Rotator/blob/main/Assemblage_ENS_01.jpg)

Mettre correctement la courroie autour de la poulie côté moteur et régler la position du moteur afin que la courroie soit tendue.
![](https://github.com/AstrAuDobson/Dobson-Camera-Rotator/blob/main/Assemblage_ENS_02.jpg)


<br><br>
Terminer en connectant le moteur à la carte arduino.