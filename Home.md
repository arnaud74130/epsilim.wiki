* Une fois le programme installé et le script d'initialisation fait, il est possible de se connecter sur le programme à l'adresse locale: localhost:3000 avec l'utilisateur admin/epsilim
* Vous devez maintenant créer le personnel afin de permettre les accès mais également la saisie de l'activité etc.

![personne](https://github.com/arnaud74130/epsilim/raw/master/data/wiki/personnes.png)

Au-delà des informations de base (nom, email etc.) il est important de saisir le rôle pour la sécurité:

## Tarifs ?
Le tarif de vente correspond à l'accord fait avec le financeur sur un type de profil. A vous de regroupe le personnel en fonction de vos profils vendus.

Exemple:

1. Directeur projet: 700€
2. Chef de projet: 500 €
3. Assistant projet: 300 € 

Le coût réel (accessible uniquement avec le droit direction (voir ci-dessous)) est établi avec le cabinet comptable et inclus (charges sociales, charges patronales, charges fiscales, etc.). Bref, combien coûte réellement la personne sur l'année.

Pour obtenir cette valeur il faut ramener ce montant annuel sur 1 journée. Ainsi, lors de la saisie de l'activité quotidienne vous pourrez suivre la consommation.

* Exemple de calcul:

Une personne coûte à l'année: 70 000 €
Le nombre de jours travaillable = 365 - week-ends (104) - jours fériés (10) => 251

coût réel = 70 000 / 251 = 278,88 €


## Au niveau des droits d'accès

1. cp (chef de projet)
  1. Ne permet pas de voir les coûts réels
  1. Ne peux pas saisir les activités sur d'autres comptes que le sien
  1. N'accède pas aux chantiers de fonctionnement/hors projet puisque ceux-ci sont en coût réel.
2. direction
  2. Accès complet sans restriction
3. ro (Direction en lecture seule), droit type pour l'administrateur du GCS, le comité exécutif, les financeurs (ARS etc.)



