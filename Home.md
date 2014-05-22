# Introduction

Le présent document décrit les principes mis en place pour suivre financièrement le GCS EPSILIM ainsi que le logiciel qui en découle. Ce système n’est pas une approche comptable, mais bien un suivi financier. Le rapprochement entre les 2 approches se fait lors des situations intermédiaires (mi-exercice par exemple).

Un des postulats est l’équivalence des résultats sur une période donnée. Une situation  fin Avril doit être la même en septembre ou novembre.

Le logiciel permet pour l’ensemble des indicateurs financiers (Charges, recettes, compte de résultat, etc.) de restreindre les calculs sur une période. 


![periode](https://github.com/arnaud74130/epsilim/raw/master/data/wiki/periode.png)

# Personnel

## Charges : Coûts/contribution
Une personne à plusieurs paramètres :

* Tarif de vente : Valeur globale définie en interne ou avec le financeur et qui doit absorber l’ensemble Salaire et fonctionnement de la structure

* Coût réel : salaire total de la personne (calculé par le cabinet comptable, il intègre salaires, charges fiscales et sociale, charges patronales, les congés payés, tickets restaurant...) divisé par le nombre de jours travaillables (cf calcul du nombre de jour vendables et travaillables). La valeur obtenue est le cout journalier réel de la personne. 

* Contribution au fonctionnement (cf calcul de la contribution au fonctionnement) 

* Contribution au hors projet (cf calcul de la contribution au hors projet)

## Recettes 

Chaque jour vendu finance les trois éléments suivants : 

![billet](https://github.com/arnaud74130/epsilim/raw/master/data/wiki/billet.png)

## Calcul du nombre de jours travaillables / vendables 

Les jours vendables sont estimés à 183 par personnel productif (chef de projet, expert projet, assistant projet) sur la base d’1 ETP temps plein. Ils correspondent à : 
	
Nombre de jours année : 	365
-	- Nombre de jours we	104
-	- Nombre de jours fériés 10
-	- Nombre de jours CA	25
-	- Nombre de jours RTT	18
-	- Nombre de fractionnés	2
-	- Nombres de CA cadre	3

= TOTAL jours travaillables	: 203 jours

x Taux d'occupation projet	: 90%

= TOTAL jours vendables	: 183	
	
Remarque : on considère que sur 203 jours travaillables, un chef de projet consacre 20 jours (soit 90%) au "hors projet" c'est à dire aux formations, veille, participation à des congrès... qui ne peuvent pas directement être affectés à un chantier projet en particulier.

## Activité
Chaque salarié complète le formulaire "activité". Il doit renseigner chaque jour le chantier sur lequel il a travaillé et le détail peut aller jusqu'au 1/4 de journée. L'affectation d'1 jour d'activité sur un chantier génère une charge et éventuellement une recette dans le chantier correspondant. 

# Chantiers

![chantiers](https://github.com/arnaud74130/epsilim/raw/master/data/wiki/chantiers.png)

* Chantiers de type "projet"

Ces chantiers correspondent à la vue analytique de la comptabilité. Ils sont liés à l’activité et permettent la génération des charges et des recettes.
L’activité génère la création d’une charge et l’autorisation de prélèvement de la recette.

* Chantiers de type "fonctionnement"

Ce chantier doit être identifié. En effet, l’activité sur ce chantier ne crée pas de recette et la taxe fonctionnement n’est pas ajoutée. 

* Chantiers de type "hors projet" (commercial/formation)

Même principe que le chantier de fonctionnement : l’activité ne génère pas de recette et la taxe hors projet n’est pas ajoutée.

* Chantiers de type "mission" (ORU/…)

Le chantier de type "mission" est un chantier qui est financé par un organisme externe (ARS) à l'euro l'euro (remboursement de charge). Pour ces missions, un budget en début d'année permet d'anticiper le montant de charges directes (salaires, sous-traitance) et indirectes (fonctionnement) à rembourser par le financeur. En fin d'exercie comptable, ces chantiers "mission" sont à l'équilibre. 
Le système permet de prendre en compte ce type de chantier en répartissant sur le nombre de jours travaillables (et non les jours vendables) la recette associée.
Le personnel de ces groupes aura une contribution au fonctionnement de 0 et une contribution hors projet de 0. Ainsi, on peut combiner un financement projet et maintenir des fonctions/pôles neutres au sein du même GCS et à travers un même logiciel. Cette combinaison permet d’obtenir la situation financière globale du GCS.

Les recettes de « fonctionnement » issues de ces chantiers neutres sont directement affectées en début d’année (en fonction des budgets validés) au chantier de fonctionnement. 

* Chantiers de type "congés" 
Le chantier de type "congés" existe uniquement pour compléter l'activité. Ce chantier n'est pas valorisé en € puisque cette charge est déjà comprime dans le "cout réel". 

# Calcul des contributions Fonctionnement et Hors Projet

## Chantiers "mission"

Les contributions au fonctionnement pour les chantiers de type "mission" sont directement affectées en début d’année (en fonction des budgets validés) au chantier de fonctionnement. Le personnel affecté à ces chantiers a une contribution au fonctionnement égal à 0.

## Calcul du fonctionnement à répartir

Le fonctionnement est réparti entre les chantiers projet (hors chantiers mission). La masse totale du fonctionnement estimée en début d’année est répartie sur le nombre de jours vendables (cf calcul du nombre de jours vendables).

## Calcul du hors projet à répartir 

Le hors projet est réparti entre les chantiers projet (hors chantiers neutres). La masse totale du hors projet estimée en début d’année (en principe 20 jours par chef de projet + sous traitance éventuellement) est répartie sur le nombre de jours vendables (cf calcul du nombre de jours vendables). 

## Exemple 

Hypothèses : Un GCS a 100 000€ de charges de fonctionnement prévues pour l'année N. Il a 2 ETP chef de projet dont le cout réel annuel est 20 000€ chacun. Le GCS héberge une "mission" qui participe à ses charges de fonctionnement à hauteur de 5k€ par an. Le nombre de jours travaillables est 203. le nombre de jours vendables est 183.

1) il faut calculer le montant de charges hors projet à répartir soit : ((cout réel annuel / 203)*(203-183))*nombre d'ETP
Charge de hors projet à répartir =(20 000€ /203)*20*2 = 3 941€

2) il faut calculer le montant de fonctionnement à répartir soit : fonctionnement année N - participation des chantiers "mission" 
Charge de fonctionnement à répartir = 100 000€ - 5 000€ = 95 000€

3) calcul des contributions
* Contribution Hors Projet = charge hors projet à répartir / (nombre de jours vendables*nombre ETP) = 3941€/366 = 10.77€

* Contribution Fonctionnement = charge fonctionnement à répartir / (nombre de jours vendables*nombre ETP) = 95k€/366 = 259.56k€


# Charges/recettes

Indicées sur l’activité. L’ajout d’un chantier dans l’activité génère charges et recettes :

![activite](https://github.com/arnaud74130/epsilim/raw/master/data/wiki/activite.png)


# Vues

Deux vues sont proposées: une vue projet/financeur et une vue réelle :

La vue projet/financeur est la vue du chef de projet en adéquation avec le financeur (accord sur un coût journalier d’un profil, négociation sur des charges, etc.) 

La vue réelle intègre sans négociation la situation réelle du projet.

## Vue projet

Prenons l’exemple d’un projet (PROJET X) de 10j, vendu à 500€ (hors investissement/sous-traitance géré à l’euro, l’euro par le financeur, dans notre cas, 3000 € investissement et 1500€ de sous-traitance) et dont vous avez pu facturer à l'ARS les 10j.

* Paramètre de la personne :
  * Coût : 500 €
  * Coût réel : 432 €
  * Taxe fonctionnement : 200€
  * Taxe Hors projet : 50€

<table>
<tr>
  <td colspan="2">Charges</td>
  <td colspan="2">Recettes</td>
  <td>solde</td>
</tr>
<tr>
 <td>Personnel</td>
 <td>10*500€</td>
 <td>Projet</td>
 <td>10*500€</td>
 <td> 0 € </td>
</tr>
<tr>
 <td>Investissement</td>
 <td> 3000 € </td>
 <td>Investissement</td>
 <td>3 000 € </td>
 <td> 0 €</td>
</tr>
<tr>
 <td>Sous-traitance</td>
 <td> 1 500 €</td>
 <td>Sous-traitance</td>
 <td>1 500 € </td>
 <td> 0 €</td>
</tr>
<tr>
 <td colspan="6" align="right">0 €</td>
<tr>
</table>

En vue projet, la charge associée au personnel englobe « en théorie » la totalité des dépenses annexes (fonctionnement, hors projet, etc.)

Cependant, cette vue est très pratique pour les discussions avec le financeur. En effet, le coût réel, le taux de contribution au fonctionnement, etc. sont des arbitrages internes et sont GCS dépendant (on pourrait avoir une dotation de l’ARS pour le fonctionnement et par conséquent supprimer cette taxe). De plus, certaines charges peuvent être soumises à négociation (ex : refus d’un déplacement, participation à hauteur de 50% sur un événement, etc.) bref, cette vue permet d’obtenir la situation vis-à-vis du financeur.

## Vue réelle

La vue réelle reflète la totalité des dépenses et impute sur la recette la part de fonctionnement et hors projet ainsi que la totalité des charges rentrées.

<table>
<tr>
  <td colspan="2">Charges</td>
  <td colspan="2">Recettes</td>
  <td>solde</td>
</tr>
<tr>
 <td>Personnel</td>
 <td>10*432€</td>
 <td>Projet</td>
 <td>10*500€</td>
 <td> -1820 € </td>
</tr>
<tr>
 <td>Fonctionnement</td>
 <td>10*200€</td>
 <td></td>
 <td></td>
 <td></td>
</tr>
<tr>
 <td>Hors-Projet</td>
 <td>10*50€</td>
 <td></td>
 <td></td>
 <td></td>
</tr>
<tr>
 <td>Investissement</td>
 <td> 3000 € </td>
 <td>Investissement</td>
 <td>3 000 € </td>
 <td> 0 €</td>
</tr>
<tr>
 <td>Sous-traitance</td>
 <td> 1 500 €</td>
 <td>Sous-traitance</td>
 <td>1 500 € </td>
 <td> 0 €</td>
</tr>
<tr>
 <td colspan="6" align="right">- 1820 €</td>
<tr>
</table>

## Ecart entre Vue projet et vue réelle

Le décalage entre la vue projet et la vue réelle a une conséquence sur l’utilisation des fonds et doit par conséquent faire l’objet d’un arbitrage avec le financeur. En effet, si le solde est positif en vue projet, et négatif en vue réel (comme dans notre exemple), le financeur devra autoriser l’utilisation du bénéfice pour absorber le déficit (ou une partie) ou requalifier ce solde positif vers un autre projet…

Par conséquent, il est très important d’obtenir la liste des projets dont le solde est positif en vue projet et négatif en vue réelle pour lancer la négociation avec le financeur.
→Chantier/Ecart Projet vs Réel

# Recettes

Au-delà du statut prévisionnel/réel, nous devons ajouter également (« à valider ») pour des recettes qui n’auraient pas encore de convention ou d’accord suffisant pour engager de façon certaine une recette réelle.

Par conséquent, nous devons lors de la création des CR ou des recettes offrir un scénario supplémentaire.

De plus, nous devons afficher la liste des chantiers ayant des recettes « à valider » afin de pouvoir suivre l’ensemble des chantiers impacté.
→Chantier/R à valider

# Pôle neutre / hors mode financement projet

La participation au fonctionnement selon la clef de répartition est directement mise en recette sur le chantier de fonctionnement. Grâce à la cartouche de restriction, nous pouvons obtenir une vision financière sur une période. Par exemple, la situation au 30 juin donnera pratiquement la moitié de la somme.

Concernant les salaires, le suivi de l’activité rend également bien compte de la situation financière si nous prenons bien garde de diviser la masse salariale sur le nombre de jours total que nous pouvons coter dans l’activité.

Avec ces deux postulats, nous pouvons suivre ces fonctions/pôles neutres du GCS. 


## Régularisation

Coût réel, coût de fonctionnement sont des estimations projetées sur un nombre de jours. Par conséquent, lors des situations comptables intermédiaires (30/06 et 31/12), nous devons effectuer une régularisation.
A ce titre, une charge/recette de type régularisation doit être créée.

# Suivi des fonds dédiés

Dans la nature des recettes nous pouvons ajouter une information entre dollars $H2007$ par exemple qui permettra dans les tableaux de bord de comptabiliser les sommes associées à ce type de fond. Vous avez ainsi toute la lattitude pour suivre des enveloppes...

→Tableaux de bord/fonds dédiés, donne la liste des projets par fond dédié avec la somme utilisée et la somme totale consommée.


