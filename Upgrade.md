To upgrade an existing installation, follow these steps:

1. To pull the newest source code from the master branch:

> `git pull origin master`

Replace _master_ with _test_ to pull the test branch.

2. To check if new dependencies should be installed:

> `composer update`

3. To update the database schema:

> `php bin/console doctrine:schema:update --force`

Only use the _--force_ parameter if you are sure what you are doing. Forcing the update can cause data loss.

4. To clear the Symfony cache:

> `php bin/console cache:clear --no-warmup --env=prod`

Replace _prod_ with _dev_ if you are running the application in the development environment.

