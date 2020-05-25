                                                                                                    Projet Web Groupe 13# 
 # Creche Parentale 

 ### Bienvenu  sur notre projet Django site de la  Crèche parentale !

Ce dépôt contient le code source de notre projet Crèche parentale . Il est composé essentiellement  de l'ensemble de l'application Django , des templates et des fichiers  statiques qui font tourner le site.
Cet application Python Django (MVT) montre  l'enregistrement des parents ,des enfants ( via login) et  la gestion de la fiche journalière de chaque enfant(dans le daily-report)  ainsi que l' utilisation de Bootstrap & JQuery sur le frontend et démonstration de la gestion des utilisateurs  (Créer / Lire / Mettre à jour / Supprimer) pour chaque objet. 

Il existe un système de connexion et d'enregistrement, avec un accès réservé aux membres.

Ce readme s'organise ainsi : 

* le contenu du repo
*  Installation

 
 # Installation 

1. Créer un virtualenv Python 3.7  et activer 'environnement
> python -m venv crechevenv

2.  Installer les dépendances

> pip install -r requirements / base.txt

3.  Créer le  projet creche 

> django-admin startproject creche
> cd /creche 
> django-admin startproject coreapp

4. Il faudra créer la base de données 

> python app/manage.py migrate

5.  Configurer la base de données mysql dans le fichier settings.py

6.  Dans le dossier crèche

> ./manage.py runserver 

 
 # Contenu 

Le répertoire  **/coreapp** contient tout ce qui est propre à Django et à la crèche  :

* Le répertoire **appmodel/models.py**contient plusieurs classes qui seront sauvegardées dans la base de donnée.Ce répertoire intéragit avec la base de donnée **MYSQL** et à chaque modification dans ce  fichier , les commandes ci-dessous  seront exécutées pour prendre les changements et mettre à jour la base de données.

> python manage.py makemigrations 

> python manage.py migrate  

*  Le répertoire  **service** contient  plusieurs  répertoires   qui correspondent  aux instances  trouvant dans le modèle(models.py). Ces instances  contiennent des méthodes personnalisées pour leurs  fonctionnements .

*  Le répertoire  **controller**( appelé view dans le modèle MVT) contient les répertoires qui  renvoient une réponse HTTP sous forme d'un fichier.json

* le répertoire **migrations** modifient la structure de la base de données.

* Le répertoire **public**  est composé des répertoires qui contiennent les fichiers statiques. Le répertoire templates contient les répertoires  globales du site. Les sous-répertoires templates des différentes applications contiennent les templates spécifiques à chaque application. il contient JQuery & Bootstrap et global.css inclus dans les fichiers.html pour toutes les pages.


Le dossier **data-repo** contient le fichier  db.sql 
 
Le répertoire **requirements/base** contient les dépendances communes aux différents environnements.


# Documentation

 * [Backlog](https://github.com/projet2019/Creche_Parentale/wiki/Backlog)
 * [model](https://github.com/projet2019/Creche_Parentale/tree/nadia/maquette)
 * [link](https://github.com/projet2019/Creche_Parentale/wiki/r%C3%A9f%C3%A9rences)
 * [user-story](https://github.com/projet2019/Creche_Parentale/wiki/User-Story)

























1. Le client : Directrice de la Crèche parentale de LLN
2. Les développeurs : 
* Joël Yepgang

*Nadia Mbarushimana