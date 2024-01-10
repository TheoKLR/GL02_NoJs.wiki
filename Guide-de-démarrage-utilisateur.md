# Guide de démarrage utilisateur

## 1. Introduction  
Le projet a été réalisé dans le cadre de l'UE GL02 de l'UTT.  

Le ministère de l'éduction nationale de la République de Sealand (SRYEM - Sealand Republic Youth Education Ministry) est engagé dans une stratégie de transformation numérique de la pédagogie de son principal établissement d'éducation secondaire. Dans le souci d'accompagner les enseignants dans l'appropriation de nouveaux moyens d'évaluation par l'informatique, le SRYEM propose l'emploi du format GIFT pour la gestion et la préparation de tests et examens en ligne.  
A ce titre, le ministère commande à notre équipe la réalisation d'un utilitaire en invite de commande qui permettra aux gestionnaires et enseignants de composer des tests au format GIFT à partir de la large banque de questions certifiée dont dispose ses services.

## 2. Configuration et Installation
Pour pouvoir utiliser correctement cet utilitaire il est nécessaire d'installer différents modules suivants:
* npm install gift-parser-ide (qui s'utilise selon la commande node Parser.js)  
* node Parser.js
* npm install prompt-sync
* npm install vcards-js --save
* npm install readline-sync
* npm install gift-parser-ide

Ainsi, le logiciel est prêt à l'emploi.  

Pour lancer l'application, il faut lancer la commande node Connexion.js depuis l'invite de commande.
  
## 3. Interface utilisateur  
L'interface utilisateur se fait via ligne de commande, cette interface comprend une fenêtre principale pour la navigation, le menu principal donne accès à des options telles que la création et la modification de tests, ainsi qu'un accès à une aide intégrée et un support utilisateur. Un système de retour d'information accompagne les actions de l'utilisateur.
## 4. Utilisation de base  
Pour commencer, lancez l'application en utilisant la commande node Connexion.js dans votre invite de commande. Ceci ouvrira la fenêtre principale de l'application, vous donnant accès au menu principal et aux différentes fonctionnalités.

Pour créer un nouveau test :
* Sélectionnez l'option "Créer un nouveau test" dans le menu principal.
* Suivez les instructions à l'écran pour saisir les informations du test, y compris le titre et les questions.
* Utilisez l'assistant intégré pour formater vos questions conformément au format GIFT.

Pour modifier un test existant :
* Choisissez "Modifier un test existant" dans le menu.
* Sélectionnez le test que vous souhaitez modifier parmi la liste affichée.
* Apportez les modifications nécessaires, en suivant les instructions à l'écran.

Pour consulter la liste des tests disponibles :
* Optez pour l'option "Voir les tests disponibles" dans le menu principal.
* Parcourez la liste pour voir les détails des tests stockés dans la banque de données.

Pour quitter l'application, sélectionnez simplement l'option "Quitter" dans le menu principal. Cela fermera l'application et vous ramènera à l'invite de commande standard de votre système.

## 5. Résolution des problèmes courants  
Pour toute question où bug lié à l'utilisation plusieurs solutions s'offrent à vous:
* Contacter NoJS, l'équipe ayant développé le logiciel. _**nathan.boutevillain@utt.fr**_
* Contacter UTTeam, l'équipe ayant rédigé le cahier des charges et assurant la maintenance du projet. _**theo.koehler@utt.fr**_


## 6. Glossaire  
* **UTT**: Université de Technologie Troyes  
* **SRYEM**: Sealand Republic Youth Education Ministry  
* **GIFT**: [https://docs.moodle.org/311/en/GIFT_format](https://docs.moodle.org/311/en/GIFT_format)  
* **IETF**. vCard Format Specification [En ligne]. RFC 6350, 2011. IETF, 2011, 74. [Consulté le 12 septembre 2016]. Disponible sur : 
[https://tools.ietf.org/html/rfc6350](https://tools.ietf.org/html/rfc6350)    
* **IETF**. Parameter Value Encoding in iCalendar and vCard [En ligne]. RFC 6868, 2013. IETF, 2013, 7. [Consulté le 12 septembre 2016]. Disponible 
sur : [https://tools.ietf.org/html/rfc6868](https://tools.ietf.org/html/rfc6868)


## 7. Conclusion  
Dans le cadre de la transformation numérique de l'éducation pour le ministère de l'Éducation de la République de Sealand. Cette application possède les principales fonctionnalités, telles que la facilité d'installation, la simplicité de l'interface utilisateur, et l'efficacité dans la création et la gestion de tests au format GIFT. La section met également en avant le support utilisateur intégré et l'engagement continu à l'amélioration du produit. L'objectif est d'assurer une expérience utilisateur fluide et de promouvoir l'intégration de cet outil dans les pratiques pédagogiques modernes, reflétant ainsi un pas en avant significatif vers une éducation plus interactive et numérisée.