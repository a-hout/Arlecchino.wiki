# Cahier des charges
Bryan Renner & Alex Houttuin

## Buts primaires
* Création d'un jeu roguelike qui est un croisement de "Balatro" et "OSU!"
* Utilisation de capteurs,
	* Accéléromètre pour se déplacer entre "couches"
* 13 niveaux, 6 stages (qui possèdent chacun 3 niveaux)
* 3 écrans,
	* Ecran main menu,
		* **New game**, on lance une nouvelle partie.
		* **Continue game**, s'il existe, on reprend une partie en cours.
		* **Settings**, 
			* Langue, soit Anglais, soit Français.
			* ...
		* **Exit**, on quitte le jeu.
	* Ecran de la carte
	* Ecran du gameplay
* Sauvegarde **automatique** à la fin de chaque niveau.

## Buts nice-to-have
* Un shop entre niveaux qui permet de procurer des powerups.
* Après la complétion de ce niveau, il est possible de continuer avec des stages au-delà.

## Planning par semaine

```mermaid
gantt

    title Arlecchino

    dateFormat  DD-MM-YYYY

    tickInterval 1week

  

    Section Documentation

    Cahier des charges           : 26-02-2026, 1w

    Rapport et vidéo: 9w

  

    Section Bryan

    Navigation carte : 05-03-2026, 3w

    Sauvegarde automatique : 1w

  

    Navigation main menu : 2w

  

    Logique stage : 1w

  
  

    Section Alex

    Logique niveau : 05-03-2026, 2w

    Logique point : 1w

    Logique points liées : 1w

    Logique cercles : 1w

    Logique score : 1w

    Logique couches + capteur: 2w

    Couplement logique stage: 1w
```
