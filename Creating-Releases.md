## Repo Summary

There are three repositories at present for Acquia CMS.

* acquia/acquia_cms - this repository, from which development happens and all releases are started.
* [acquia/acquia-cms-project](https://github.com/acquia/acquia-cms-project) - the public facing repository (eventually), from which customers will run `composer create-project` and our UIs will pull deploy artifacts.
* [acquia/sf-acms](https://github.com/acquia/sf-acms) - a Site Factory specific repository that builds and stores its' own version of ACMS releases, customized to run inside ACSF.

## Development and CI Workflow

* Developers checkout a feature branch on their local machines, commit code
* Developers push the feature branch to the repository, open a PR against the 'develop' branch.
* Tests run, and if passing and all peer-review feedback has been implemented, a technical lead will merge the PR.
* This will deploy the merged commits to our ACE integration environment, and kick off a build to on acquia/sf-acms to deploy the commits to our ACSF integration environment.

## Cutting and Deploying Releases

* A release engineer will create a release branch off of develop, and cut a tag against HEAD on that branch and push it to the main repo.
* The RE will then deploy the new tag to the Stage environment in our ACE and ACSF integration environments, where UAT will take place.
* Once UAT is completed, a PR will be issued to merge the release branch (and its' tag) into the 'main' branch. HEAD on 'main' should always represent the most recent `known deployable` state at any given point in time.
* This merge PR will generate a similar tagged release build in the 'acquia/sf-acms' repository.
* The RE will then deploy the tagged release to Production in both our ACE and ACSF integration environments.
* The RE will create Github releases on the [main repo](https://github.com/acquia/acquia_cms/releases) and [ACSF repo](https://github.com/acquia/sf-acms/releases).
* Product and the technical lead will work together to create release communications (process TBD)

## Updating customer applications

* `acquia/acquia-cms-project` and  configures its composer.json file to pull in any tagged releases with a simple `composer update`.

## ACMS Release Naming conventions

* Acquia CMS follows [Drupal community release naming conventions](https://www.drupal.org/docs/develop/git/git-for-drupal-project-maintainers/release-naming-conventions).

