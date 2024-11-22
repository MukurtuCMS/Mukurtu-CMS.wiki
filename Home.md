This wiki is intended to help developers set up and contribute to Mukurtu CMS. For end-user documentation, see [Mukurtu User Manual](https://mukurtudocs.readthedocs.io/en/latest/).

## Installing Mukurtu CMS for Development


* Install Mukurtu using the normal DDEV installation steps (see the README.md).
* Remove the composer-installed Mukurtu and replace with a git checkout:
```
cd web/profiles/contrib
rm mukurtu-cms -rd
git clone git@github.com:MukurtuCMS/Mukurtu-CMS.git mukurtu-cms
ddev composer config repositories.local-dev path web/profiles/contrib/mukurtu-cms
# composer update will switch to the git checkout, but delete the directory...
ddev composer update
# ...so it needs to be checked out again. Future composer update calls will leave it in place.
git clone git@github.com:MukurtuCMS/Mukurtu-CMS.git mukurtu-cms
ddev composer update
```
* Now changes to the `web/profiles/contrib/mukurtu-cms/composer.json` file will affect the overall project.

## Updating Composer Dependencies

When using `ddev composer`, it will always modify the root `composer.json` file, regardless of which directory the terminal is in. So in order to add a new dependency to `web/profiles/contrib/mukurtu-cms/composer.json`, the path must be passed to composer, such as this:

```
ddev composer require drupal/example --working-dir=web/profiles/contrib/mukurtu-cms --no-update --no-install
```

And then the root composer can take it into account and install it with:
```
ddev composer update
```

Because adding a dependency is so verbose to do via command line, it may be easier to simply edit the `composer.json` file to add a dependency. Either way, a `composer.lock` file should only be generated at the root level, not within the install profile directory.
