* config/parameters.yml aangemaakt
* composer install
* chmod -R 777 var
* php bin/console doctrine:database:create
* php bin/console doctrine:schema:create
* php bin/console fos:user:create testuser testuser@whatever.com p@ssw0rd
* change roles to a:2:{i:0;s:10:"ROLE_ADMIN";i:1;s:16:"ROLE_SUPER_ADMIN";}
