# Installation d'un environnement de développement pour un nouvel arrivant sur le projet.

## Installation de la plateforme web
Commencer par installer :
- Apache
- Php7
- Mysql
- Composer

Cloner ensuite le dépôt XRS_Ide à l'endroit de votre choix sur votre système de fichier : `git clone git@gitlab.com:redmints/XRS_Ide.git`

Faire ensuite pointer le serveur web dans XRS_Ide/public : modifier la constante RootDirectory dans le fichier `/etc/apache2/apache.conf`

Créer une base de données Mysql

Se mettre dans le répertoire XRS_Ide puis :
- Copier le .env.example en le renommant .env : `cp .env.example .env`
- Indiquer les paramètres de connexion à la base de données dans le fichier .env ainsi que dans le fichier addUser.py
- `composer update`
- `php artisan key:generate`
- `php artisan migrate:install`
- `php artisan migrate`
- `composer dumpautoload`
- `sudo chown www-data docker/*.sh`

A partir de là vous devriez avoir accès à la plateforme web à partir de localhost

## Installation de l'environnement docker

Commencez par :

- Générer une clé pour vous inscrire : `python adduser.py NOM Prénom 4` puis vous inscrire sur la plateforme
- Installer docker
- Installer sshpass
- Installer webssh : `pip install webssh`

Faire un premier build à la main pour vérifier que docker fonctionne bien. Pour cela, créez un projet dans l'interface web. A partir de là, un fichier "1.machine" a du être créé dans XRS_Ide/docker. Se mettre ensuite dans le répertoire XRS_Ide/public puis exécuter la commande suivante : `../docker/build.sh 1`

Editez le fichier `resources/views/ide.blade.php` puis ligne 63, dans l'adresse de l'iframe, remplacez les valeurs xeyrus.com par localhost et 4433 par 1664. Remplacez également le HTTPS en HTTP

Se mettre dans un autre TTY et lancer webssh : `wssh --port=1664`