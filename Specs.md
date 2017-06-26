## US1 : Paramétrer mon entreprise :
Mon entreprise se définit par :
- Un nom ou raison sociale
- Un numero siret 
- Un logo
- Des horaires d’ouverture 
 
## US2 : CRUD client
- Un client est défini par les propriétés suivantes :
- Un nom
- Un numéro de téléphone fixe
- Un numéro de téléphone portable
- Une adresse
- Une adresse mail
- Une note de 1 à 5
 
## US3: CRUD appareil
Un client possède un ou plusieurs appareils, dont les propriétés sont les suivantes :
- Une adresse (si celle-ci n'est pas définie, c'est celle du client qui est utilisée)
- Marque
- Numéro de série
- Date d’installation
- Date de mise en service
 
## US4: Entretenir un appareil
- Un appareil est entretenu chaque année, avant ou après une période de chauffe, pour chaque entretien on note :
- La date et l’heure (à pré remplir grâce au rendez-vous)
- La ou les personnes présentes
- Commentaires 
- Résultat du test fumée
 
## US5 : Proposer un rendez-vous client
Un client m’appelle et souhaite faire entretenir son appareil. 
Je retrouve le client dans l’application grâce à son nom ou son numéro de téléphone et je souhaite lui proposer un rendez-vous. 

Lorsqu’un autre client a déjà un rendez-vous dans un rayon de n kilomètres, l’application m’affiche en priorité les créneaux adjacents
=> chaque créneau indiquera la distance et le temps de parcours entre les 2 clients.

Lorsqu’aucun rendez-vous n’est déjà présent dans le secteur, l’application me propose les premiers créneaux disponibles à partir du lendemain, selon les horaires d’ouverture définies
 
## US6: Organiser une tournée
Plusieurs jours à l’avance je souhaite organiser une tournée client, dans un secteur donné. 
Je saisie une adresse ou un client autour duquel souhaite organiser ma tournée.
L’application me propose l’ensemble des clients dans un secteur de n kilomètres autour du point défini.
 
## US7: Réaliser ma tournée
 
## US8: Réaliser une intervention
