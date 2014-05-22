# Introduction

Le présent document décrit les principes mis en place pour suivre financièrement le GCS EPSILIM ainsi que le logiciel qui en découle. Ce système n’est pas une approche comptable, mais bien un suivi financier. Le rapprochement entre les 2 approches se fait lors des situations intermédiaires (mi-exercice par exemple).

Un des postulats est l’équivalence des résultats sur une période donnée. Une situation  fin Avril doit être la même en septembre ou novembre.

Le logiciel permet pour l’ensemble des indicateurs financiers (Charges, recettes, compte de résultat, etc.) de restreindre les calculs sur une période. 


![periode](https://github.com/arnaud74130/epsilim/raw/master/data/wiki/periode.png)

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

# Chantiers

![chantiers](https://github.com/arnaud74130/epsilim/raw/master/data/wiki/chantiers.png)

* Chantiers projet

Ces chantiers correspondent à la vue analytique de la comptabilité. Ils sont liés à l’activité et permettent la génération des charges et des recettes.
L’activité génère la création d’une charge et l’autorisation de prélèvement de la recette.

* Chantiers de Fonctionnement

Ce chantier doit être identifié. En effet, l’activité sur ce chantier ne crée pas de recette et la taxe fonctionnement n’est pas ajoutée. 

* Chantiers Hors projet (commercial/formation)

Même principe que le chantier de fonctionnement l’activité ne génère pas de recette et la taxe hors projet n’est pas ajoutée.

* Chantiers neutres (ORU/…)

Le système permet de prendre en compte ce type de chantier en répartissant sur le nombre de jours total (et non les jours de production) la recette associée.
Le personnel de ces groupes aura une taxe fonctionnement de 0 et une taxe commerciale également nulle. Ainsi, on peut combiner un financement projet et maintenir des fonctions/pôles neutres au sein du GCS à travers un même logiciel. Cette combinaison permet d’obtenir la situation financière globale du GCS.

Les recettes de « fonctionnement » issues de ces chantiers neutres sont directement affectées en début d’année (en fonction des budgets validés) au chantier de fonctionnement. 

# Fonctionnement et Hors Projet

## Calcul des taxes
Voir la section sur le Personnel
Chantier
L’activité sur ces chantiers ne génère pas de recettes ! Les recettes sont perçues par les chantiers projet.

## Chantiers neutres
Les recettes de « fonctionnement » issues de ces chantiers neutres sont directement affectées en début d’année (en fonction des budgets validés) au chantier de fonctionnement. Le personnel affecté à ces chantiers à une taxe de fonctionnement égal à 0.

## Clef de répartition pour les pôles neutres
Ces clefs permettent de répartir sur les différents pôles/fonctions la charge de fonctionnement. Le reste devra être absorbé par les projets grâce à la taxe fonctionnement par journée travaillée.

## Locaux et associés
Clef = surface utile et prorata sur la totalité
EDF, etc..

## Personnel et autres types de charges
Clef = Nombre d’ETP

## Calcul du fonctionnement à répartir 
Le fonctionnement est réparti entre les chantiers qui génèrent des recettes (jours vendus, hors chantiers neutres). La masse totale du fonctionnement estimée en début d’année est répartie sur le nombre de jours vendables (en principe 183 jours par chef de projet pour notre exemple).

## Calcul du hors projet à répartir 

Le hors projet est réparti entre les chantiers qui génèrent des recettes (jours vendus, hors chantiers neutres). La masse totale du hors projet estimée en début d’année (en principe 20 jours par chef de projet + sous traitance éventuellement) est répartie sur le nombre de jours vendables (en principe 183 jours par chef de projet). 

## Calcul du nombre de jours vendables 

Les jours vendables sont estimés à 183 par personnel productif (chef de projet, expert projet, assistant projet) sur la base d’1 ETP temps plein (sont exclus les chantiers neutres (ex:ORU)). Ils correspondent à (toujours dans notre exemple): 
	
Nombre de jours année : 	365
-	Nombre de jours we	104
-	Nombre de jours fériés	10
-	Nombre de jours CA	25
-	Nombre de jours RTT	18
-	Nombre de fractionnés	2
-	Nombres de CA cadre	3

Soit TOTAL jours travaillés	203 jours x Taux d'occupation projet	0,9 =

Soit TOTAL jours vendables	183	
	
 
En 2013, le nombre de jours vendables (vendus) a été calculé au réel à postériori pour le calcul des situations. 

# Personnel

## Coûts/taxes
Une personne à plusieurs paramètres :

* Coût : Valeur globale qui doit absorber l’ensemble Salaire et fonctionnement de la structure

* Coût réel : salaire total de la personne par jour travaillable (203). Cette valeur est obtenue par le cabinet comptable à la fin de l’année et permet de définir un coût journalier.

Coût de fonctionnement (Taxe fonctionnement) : Nous établissons le montant estimé du fonctionnement pour l’année que nous répartissons sur les jours vendables (183 en principe mais en 2013, prise en compte des éléments réels).

Hors projet (Taxe hors projet) : si 90% des jours de production sont utilisés pour absorber le fonctionnement il reste donc 10% des jours pour des missions hors des projets (actions commerciales, formation).  Il faut donc évaluer ce coût et le répartir sur les jours vendables (183 en principe mais en 2013, prise en compte des éléments réels).

## Recettes 

Chaque jour vendu finance les trois éléments suivants : 

![billet](https://github.com/arnaud74130/epsilim/raw/master/data/wiki/billet.png)

## Jours de production

Nombre de jours total – congés - … *coef = J
Coef : taux non facturable (préparation des projets, etc.)
Pour EPSILIM , coef = 0.9
J=183

Le coef engendre le temps et donc la somme pour les actions hors projet. Dans notre exemple, il reste 10%. 

Ce calcul n’est pas valable pour les pôles neutres (ORU/ … ) . La recette est répartie sur l’ensemble des jours travaillés de l’année.

## Régularisation

Coût réel, coût de fonctionnement sont des estimations projetées sur un nombre de jours. Par conséquent, lors des situations comptables intermédiaires (30/06 et 31/12), nous devons effectuer une régularisation.
A ce titre, une charge/recette de type régularisation doit être créée.

# Charges/recettes

Indicées sur l’activité. L’ajout d’un chantier dans l’activité génère charges et recettes :

![activite](https://github.com/arnaud74130/epsilim/raw/master/data/wiki/activite.png)


# Ecart entre Vue projet et vue réelle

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

# Suivi des fonds dédiés

Dans la nature des recettes nous pouvons ajouter une information entre dollars $H2007$ par exemple qui permettra dans les tableaux de bord de comptabiliser les sommes associées à ce type de fond. Vous avez ainsi toute la lattitude pour suivre des enveloppes...

→Tableaux de bord/fonds dédiés, donne la liste des projets par fond dédié avec la somme utilisée et la somme totale consommée.


