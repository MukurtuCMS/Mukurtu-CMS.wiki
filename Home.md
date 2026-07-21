This wiki is intended to help developers set up and contribute to Mukurtu CMS. For end-user documentation, see [Mukurtu User Manual](https://mukurtu-user-manual.readthedocs.io/).

## Updating Mukurtu CMS for Development (DDEV)

* Install Mukurtu using the normal DDEV installation steps (see the [README.md](https://github.com/MukurtuCMS/Mukurtu-CMS#install-mukurtu-with-ddev)).
* Remove the composer-installed Mukurtu and replace with a git checkout:

From project root:
```bash
rm -rf web/profiles/mukurtu mukurtu-src
git clone -b <branch-name> git@github.com:MukurtuCMS/Mukurtu-CMS.git mukurtu-src
ddev composer config repositories.local-dev \
  '{"type":"path","url":"mukurtu-src","options":{"symlink":false}}'
ddev composer upgrade mukurtu/* -W
ddev composer upgrade -W
ddev drush updb -y && ddev drush cr
```
* Now changes to the `web/profiles/mukurtu/composer.json` file will affect the overall project.

Or, clone the whole repo, and checkout branches as needed.

```bash
rm -rf web/profiles/mukurtu mukurtu-src
git clone git@github.com:MukurtuCMS/Mukurtu-CMS.git mukurtu-src
ddev composer config repositories.local-dev \
  '{"type":"path","url":"mukurtu-src","options":{"symlink":false}}'
git checkout <branch_name>
ddev composer upgrade mukurtu/* -W
ddev composer upgrade -W
ddev drush updb -y && ddev drush cr
```

## Updating Composer Dependencies

When using `ddev composer`, it will always modify the root `composer.json` file, regardless of which directory the terminal is in. So in order to add a new dependency to `web/profiles/mukurtu/composer.json`, the path must be passed to composer, such as this:

```bash
ddev composer require drupal/example --working-dir=web/profiles/mukurtu --no-update --no-install
```

And then the root composer can take it into account and install it with:
```bash
ddev composer update
```

Because adding a dependency is so verbose to do via command line, it may be easier to simply edit the `composer.json` file to add a dependency. Either way, a `composer.lock` file should only be generated at the root level, not within the install profile directory.
