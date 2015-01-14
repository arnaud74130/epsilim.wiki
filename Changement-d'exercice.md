Lors du changement d'exercice afin d'éviter à nouveau la saisie des collaborateurs, des chantiers, des types de recettes etc.

Création de l'exercice et des types de charges obligatoires (PERSONNEL, FONCRIONNEMENT, HORS_PROJET)
rake import:setup_epsilim[2015] RAILS_ENV=production

Clone des types de charges/recettes, fournisseurs, personnel, chantier de l'exercice précédent, par exemple:
rake import:clone_types[2014,2015] RAILS_ENV=production

