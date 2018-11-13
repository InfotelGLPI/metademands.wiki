<!-- TITLE: Notice du plugin Metademands -->

Besoin initial
==============

Beaucoup d'utilsiateurs de GLPI souhaitent mettre en place des demandes standards, donc des formulaires personnalisés afin de créer des tickets multiples (affectés à X groupes différents).

La création d’une méta-demande doit générer un ticket contenant les informations provenant du wizard et y lier des tickets liés si besoin.

Le plugin « metademands »
=========================

Un plugin GLPI « metademands » a été développé pour prendre en charge le processus de création d’une demande standard (méta-demande).

**Dans ce document, demande standard = méta-demande.**

Menu principal
=========================

Le menu principal du plugin, permet de :

-   Configurer une méta-demande, en spécifiant le formulaire de la méta-demande et en saisissant les données du ticket lié (dépend d’un droit de configuration).

-   Saisir une méta-demande, avec le formulaire sélectionné. Cela déclenche le processus de création de ticket dans GLPI.

![](https://raw.githubusercontent.com/InfotelGLPI/metademands/master/wiki/a85458a63d6536a4bb288fc6807c8dae.png)

Configurer des méta-demandes
=========================

La configuration des méta-demandes concerne :

-   la création de nouveaux intitulés de méta-demandes

-   La configuration des champs des formulaires

-   La configuration des tickets créés par la méta-demande

Créer une méta-demande
=========================

Le processus de création d’une méta-demande est le suivant :

## Création de la méta-demande

Il est possible d’ajouter des méta-demandes en cliquant sur « **Configurer les demandes** » dans le menu du plugin.

Exemple de mise en place :

![](https://raw.githubusercontent.com/InfotelGLPI/metademands/master/wiki/b82ae03b59479a0fff6399ee1ca1f09b.png)

Une URL (liée à chaque méta-demande) sera générée (pour être utilisables directement depuis un lien sur intranet).

Le champ « **Catégorie** » est obligatoire car il permet de relier une méta-demande à une catégorie de ticket.

## Créer le Wizard de la méta-demande

Le plugin permettra de lister les champs proposés / obligatoire de la demande, pour ensuite générer automatiquement le Wizard de création de demande (par l’utilisateur).

Exemple de mise en place :

![](https://raw.githubusercontent.com/InfotelGLPI/metademands/master/wiki/1e82488c75bac9ae81ea59a530b9e34c.png)

## Saisir des méta-demandes

La saisie des méta-demandes concerne :

-   Le choix de la méta-demande à saisir.

-   La saisie du formulaire de la méta-demande.

-   La création du ticket résultant.

En cliquant sur le bouton « **Saisir une demande** », ou en cliquant sur le « **+** », il est possible de remplir les formulaires grâce à un suivi pas à pas. La saisie du formulaire de la méta-demande va permettre de créer les tickets.

Tout d’abord il faut choisir la méta-demande :

![](https://raw.githubusercontent.com/InfotelGLPI/metademands/master/wiki/9a792af32fffc8b45ff9c7cf720c0c18.png)

Ensuite il faut remplir la méta-demande :

![](https://raw.githubusercontent.com/InfotelGLPI/metademands/master/wiki/84d693b2ba4db4023f376e2b61557dbe.png)

Il est possible de revenir en arrière à chaque étape, afin de corriger les éventuelles erreurs.

Après la validation de formulaire, le ticket est créé dans GLPI (les informations du wizard seront présente dans la description du ticket).

> Exemple de wizards générés :

![](https://raw.githubusercontent.com/InfotelGLPI/metademands/master/wiki/03b0bd9d45bb89c453645c84e199eae5.png)

![](https://raw.githubusercontent.com/InfotelGLPI/metademands/master/wiki/03b0bd9d45bb89c453645c84e199eae6.png)

Après chaque validation de formulaire, les tickets liés sont créés dans GLPI.

| **Remarque** |
|-----------------|


-   Tant qu’il existe une méta-demande dans les sous-demandes, il sera demandé de remplir le formulaire concerné. Par exemple, une sous-demande est une méta-demande, qui contient elle-même une autre méta-demande etc…

## Liens vers les méta-demandes

Après avoir créé une méta-demande, le plugin génère une url qui permettra d’accéder à la saisie du formulaire.

Cette url sera visible dans la fenêtre principale de la méta demande :

![](https://raw.githubusercontent.com/InfotelGLPI/metademands/master/wiki/b59f4b9d97d1720a4ac796903743e2f7.png)

Fonctions avancées du plugin « metademands »
============================================

Le plugin « metademands » propose des fonctions supplémentaires.

Configuration avancée des méta-demandes
---------------------------------------

La configuration avancée des méta-demandes concerne :

-   La configuration des champs du ticket père (champs obligatoires du gabarit de ticket)

-   La configuration de l’enchainement des tickets de la méta-demande

### Champs du ticket père

L’onglet « **Champs du ticket père** » permet de définir les champs à remplir pour le ticket père de la méta-demande.

![](https://raw.githubusercontent.com/InfotelGLPI/metademands/master/wiki/56874d097d01038dcff630518b3fb433.png)

Après avoir saisi et validé une méta-demande, le ticket père sera pré-rempli avec ces valeurs.

| **Remarques** |
|-----------------|


-   Les champs du ticket père sont synchronisés en fonction du gabarit de l’entité, ou de la catégorie de la méta-demande. 

-   Si des champs obligatoires sont définis dans le gabarit, ils seront directement ajoutés dans l’onglet « **Champs du ticket père** » et non supprimables.

### Création des sous-demandes

L’onglet « **Création des sous-demandes** » permet de configurer l’enchainement des tickets de la méta-demande.

![](https://raw.githubusercontent.com/InfotelGLPI/metademands/master/wiki/658fe857b0a498a8a6b5632ef7efe98a.png)

![](https://raw.githubusercontent.com/InfotelGLPI/metademands/master/wiki/658fe857b0a498a8a6b5632ef7efe98b.png)

Tout d’abord, il faut choisir le type de sous-demande : « **Ticket** » ou « **Méta-demande** ». Si le type est « **Ticket** », les champs standards de création de tickets apparaissent. Si le type est « **Méta-demande** », une liste de méta-demandes s’affiche.

Il est possible d’ajouter plusieurs sous-demandes de type ticket, par contre une seule sous-demande de type méta-demande peut être ajoutée.

Les sous-demandes sont affichées sous forme de liens cliquable, pour permettre d’accéder à leur fiche et faire d’éventuelles modifications.

| **Remarques**  |
|------------------|


-   Les données du ticket père sont ajoutées dans le champ de la description.

-   La description du ticket père est transmise à la suite de la description de chaque ticket fils.

### Fonctionnement de l’ordre d’enchainement

Il est possible de définir un ordre d’enchainement en choisissant de créer une sous-demande après une autre. Cela est possible en sélectionnant une sous-demande dans le champ « Créer après la sous-demande »

Si le champ « Créer après la sous-demande » est vide, la sous demande ne dépend pas d’un ordre d’exécution précis. L’ordre s’affiche alors en « Racine », dans la liste des sous-demandes.

**Attention** : Si la sous-demande est une méta-demande, elle ne dépend d’aucun ordre d’exécution, son ordre est en « Racine ».

Gestion des tickets enfants créés
---------------------------------

Les tickets enfants créés dans l’enchainement de la méta-demande doivent respecter certaines contraintes.

### Choix ticket simple/méta-demande

Le ticket enfant créé lors de l’enchainement de la méta-demande peut être une autre méta-demande ou un ticket simple. Voir le paragraphe *Ajout des sous-demandes*

### Création de ticket suivant à la volée

Lorsque le ticket est résolu ou clos, le suivant est créé à la volée.

### Gestion de clôture du ticket

La fermeture d’un ticket doit vérifier plusieurs points :

-   Un ticket « père » ne sera pas clôturé sans que l’ensemble de ses tickets « fils » ne soient déjà clôturés.

-   La fermeture du ticket « fils » ne doit pas entrainer de notification.

### Blocage de la configuration des sous-demandes/duplication

Lorsque les tickets de la méta-demande sont créés dans GLPI, la configuration de la méta-demande concernée est limitée.  
Il est alors impossible de modifier l’ordre ou d’ajouter des sous-demandes. Cela est mis en place pour garder l’intégrité de l’enchainement des tickets en cours dans GLPI.

Pour pallier à cela il est possible de dupliquer la méta-demande. Cela a pour effet de la copier à l’identique, il est ainsi possible faire les modifications souhaitées.

| **Remarques** |
|-----------------|


-   Si les tickets en cours de la méta-demande sont tous supprimés définitivement, les sous-demandes deviennent de nouveau configurables.

Onglet de suivi d’avancement des tickets
----------------------------------------

Un onglet sera visible au niveau du ticket « pères »de GLPI pour le suivi de l’avancement des tickets « fils » :

-   **Statut** : correspond au statut du ticket. Il peut prendre les 5 valeurs
    natives dans l’outil :

    -   « Nouveau »

    -   « En cours »

    -   « En attente »

    -   « Résolu»

    -   « Clos»

-   **Date SLA** : correspond à la date d’engagement de réalisation de la tâche du ticket « fils » vis-à-vis du SLA du ticket « père ». Cette date correspond dans l’outil à la « Date d’échéance ».

-   **Etat SLA** : Indicateur de suivi du ticket. Il s’agit d’un champ automatique, calculé en fonction de la SLA configurée dans GLPI. Il peut prendre les valeurs suivantes :

    -   « En retard » si le ticket n’est pas fermé et que la Date SLA est dépassée.

    -   « A faire » si le ticket n’est pas fermé et que 75% de la durée de l’engagement est passée.

![](https://raw.githubusercontent.com/InfotelGLPI/metademands/master/wiki/8686e9726f2cd048c830be44c9995cba.png)

Au niveau de l’enchaînement des tickets, si le suivant n’est pas encore créé, la ligne apparait en gris. Si l’état SLA est « En retard », la ligne apparait en rouge.  
Si l’état SLA est « A faire », la ligne apparait en jaune.

Création semi-automatique de tickets « fils »
---------------------------------------------

Au niveau des tickets de GLPI, un bouton permettra de créer un ticket « fils ». Le lien entre les 2 tickets sera réalisé automatiquement. Dans ce ticket « fils», le groupe demandeur devra être pré rempli de la façon suivante :  

Groupe du demandeur du ticket « fils » = Groupe attribué du ticket « père ».

Ce bouton sera injecté au formulaire du ticket en Ajax grâce au plugin Méta-demande.

Configuration du plugin
-----------------------

![](https://raw.githubusercontent.com/InfotelGLPI/metademands/master/wiki/3e12202fb053452c6555d04e7c27f249.png)

Le plugin peut être configuré en cliquant sur l’icone

![](https://raw.githubusercontent.com/InfotelGLPI/metademands/master/wiki/8ac353c6c38c03bea53384f481ada295.png)

Plusieurs éléments peuvent être configurés :

-   **Activer la transformation d'un ticket en méta-demande** :

Un ticket simple peut devenir une méta-demande si sa catégorie correspond celle d’une méta-demande.

-   **Activer les champs application et environnement**

Deux champs supplémentaires « Application et Environnement » peuvent être ajoutés. Ils apparaissent dans le formulaire des tickets et des sous-demandes de type ticket.

-   **Balise du ticket père**

Une balise s’affiche au début du titre du ticket père de la méta-demande, pour qu’il soit reconnaissable dans la liste de tickets.

-   **Balise du ticket enfant**

Une balise s’affiche au début du titre du ticket fils de la méta-demande, pour qu’il soit reconnaissable dans la liste de tickets.

-   **Voir les informations du demandeur dans le formulaire**

Cette option permet de voir les informations du demandeur du ticket lors de la saisie du formulaire de la méta-demande. Par défaut, le demandeur est l’utilisateur qui saisit la méta-demande.
