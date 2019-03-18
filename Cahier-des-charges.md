# Darwin's Lab

## Contexte
Projet développé en C# pour le cours .NET de troisième année, filière DLM à la HE-Arc.

Haute École Arc Ingénierie, Neuchâtel, Suisse. 2018/19
## Principe

Évolution d'une population générée aléatoirement. Les individus évoluent en fonction du temps. Le système est basé sur une variation d'un algorithme génétique. L'utilisateur n'a pas de contrôle sur la simulation. Cette dernière est organisée par "tours". Durant chaque tour, les créatures doivent se nourrir et se rendre dans une zone "sécurisée" pour survire. Celles qui survivent peuvent alors se reproduire et transmettre leurs gènes.

## Détail d'un cycle de la simulation

### 1. Apparition de la nourriture
Les créatures attendent que la nourriture apparaisse. Cette dernière apparaît aléatoirement sur la carte.

### 2. Chasse
Les créatures partent à la recherche de nourriture. Une fois rassasiée, elles essaient de rejoindre la zone sécurisée. D'autres événements pourraient être implémentés par exemple des interactions entre créatures.

### 3. Retour à la zone sécurisée
Les créatures essaient de rejoindre la zone sécurisée avant la fin du temps imparti. Celles d'entre elles qui échouent sont éliminées.

### 4. Reproduction
Les créatures correctement nourries se reproduisent et transmettent leurs gènes avec leur progéniture.

## Carte
Une carte ronde contient une zone centrale considérée comme dangereuse. Toute créature présente dans cette zone à la fin d'un tour est éliminée. La zone extérieure est la zone de repos des individus. Ces derniers y débutent et terminent chaque tour. Au début de chaque cycle, de la nourriture apparaît sur la carte et est retirée à la fin.

## Interfaces
L'interface du programme permet de démarrer une nouvelle simulation. Les paramètres initiaux sont modifiables par l'utilisateur. Parmi ces derniers on retrouve notamment : 

- Le nombre de créatures initiales
- La quantité de nourriture apparaissant à chaque tour

L'observateur peut cliquer sur une créature pour visualiser les paramètres de cette dernière.

## Fonctionnalités supplémentaires
 * Ajouter des attributs aux créatures
 * Améliorer l'interface

