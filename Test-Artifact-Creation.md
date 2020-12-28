Check out acquia_cms on the latest tagged end of sprint release, for example 1.0.0-beta5, and run composer update.

`git checkout 1.0.0-beta5`

`composer update`

## Install Acquia CMS
This assumes you have [Drush launcher](https://github.com/drush-ops/drush-launcher) installed globally. Check this with `drush --version`.

Make sure to first provide Site Studio API and organization keys:

`export SITESTUDIO_API_KEY=foo`

`export SITESTUDIO_ORG_KEY=bar`

If installing using Acquia Cloud IDE:

`drush site:install acquia_cms --yes --account-pass admin`

If installing locally, omit the `--yes` flag and provide your database credentials.

`drush site:install acquia_cms --account-pass admin`

After successful installation, create your artifacts.

## Create artifacts

`mysqldump -u [user] -p drupal | gzip -c > tests/acms.sql.gz`

`tar -zcvf tests/acms-files.tar.gz docroot/sites/default/files`

### Repeat for Starter and PubSec Modules

Run the following to enable Starter:

`drush en acquia_cms_development -y`

`drush pmu shield -y`

`drush en acquia_cms_starter -y`

**Create Starter artifacts**

`mysqldump -u [user]  -p drupal | gzip -c > tests/acms-starter.sql.gz`

`tar -zcvf tests/acms-files-starter.tar.gz docroot/sites/default/files`

Run the following to disable Starter, delete Starter nodes, and enable PubSec:

`drush pmu acquia_cms_starter -y`

`drush entity:delete node`

`drush en acquia_cms_demo_pubsec -y`

**Create PubSec artifacts**

`mysqldump -u [user]  -p drupal | gzip -c > tests/acms-pubsec.sql.gz`

`tar -zcvf tests/acms-files-pubsec.tar.gz docroot/sites/default/files`

## Commit the new artifacts

Switch to a new branch

for example,

`git checkout -b "update-artifacts-[tag name]"`

`git add .`

`git commit -m "Updating test artifacts for [tag name, eg. 1.0.0-beta5]."`

push your changes to remote and open a pull request.
