Here are the steps for setting up Nexxus on your own server environment.

* config/parameters.yml aangemaakt
* composer install
* chmod -R 777 var
* php bin/console doctrine:database:create
* php bin/console doctrine:schema:create
* php bin/console fos:user:create **testuser testuser@whatever.com p@ssw0rd**
* php bin/console fos:user:promote **testuser** ROLE_ADMIN
