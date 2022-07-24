# Matériel nécessaire
- Carte Arduino UNO <br>
- Carte de type Prototype Shield<br>
- Carte moteur pas à pas A4988<br>
- Moteur NEMA 17 (ici, j'utilise un moteur 1.9 degré)<br>
- Courroie GT2 6mm lg 30cm fermeée<br>
- Alimentation 12Vdc pour alimenter le moteur NEMA<br>
- Câble USB compatible de la carte arduino<br>
- Condensateur 100nF <br>
- 3 galets avec roulements à billes intégrés (idem imprimantes 3d)<br>



# Schéma de câblage
Pins de la carte A4988 : <br>
![](https://github.com/AstrAuDobson/Dobson-Camera-Rotator/blob/main/A4988.jpg)

Schéma complet :   <br>
![](https://github.com/AstrAuDobson/Dobson-Camera-Rotator/blob/main/schema_cablage.png)

ASTUCE : vous ne savez pas comment votre moteur pas à pas est câblé en interne, suivez ce tuto:<br>
https://www.lesimprimantes3d.fr/forum/topic/6787-tuto-step-by-step-autour-des-moteurs-pas-%C3%A0-pas-part-1/  <br>


# Software
Lien vers le firmware a téléverser sur la carte arduino : <br>
http://www.scopefocus.info/home/rotator/ArduinoRotatorFirmware_ver1008.zip?attredirects=0&d=1 <br>

Veuillez bien vérifier l'attribution des pins avant de téléverser le code : <br>
![](https://github.com/AstrAuDobson/Dobson-Camera-Rotator/blob/main/adaptation_code_arduino.jpg)


<br>
Lien vers le pilote ASCOM à installer sur l'ordinateur: <br>
http://www.scopefocus.info/home/rotator/RotatorASCOMdrvier_ver603c.zip?attredirects=0&d=1 <br>


# Impression 3d

Imprimer les fichiers, ils sont conçus pour pouvoir être imprimés avec une imprimante dont le plateau est de taille  220*200mm, cependant, pour le support, il sera peut-être nécessaire de passer le paramètre "adhérence plateau" à "Aucun". <br>
![](https://github.com/AstrAuDobson/Dobson-Camera-Rotator/blob/main/impression3d.jpg)




