## Repo Summary

There are three repositories at present for Acquia CMS.

* acquia/acquia_cms - this repository, from which development happens and all releases are started.
* [acquia/acquia-cms-project](https://github.com/acquia/acquia-cms-project) - the public facing repository (eventually), from which customers will run `composer create-project` and our UIs will pull deploy artifacts.
* [acquia/sf-acms](https://github.com/acquia/sf-acms) - a Site Factory specific repository that builds and stores its' own version of ACMS releases, customized to run inside ACSF.

## Integration Applications and Environments:

There are two integration applications for ACMS in Acquia Cloud, each with their own environments:

* [One for ACE](https://cloud.acquia.com/a/applications/f63c4427-2738-4e14-a756-5f7b80b74062)
  * [Dev](orionacmsdev.prod.acquia-sites.com)
  * [Test](orionacmsstage.prod.acquia-sites.com)
  * [Prod](orionacms.prod.acquia-sites.com)

* [One for ACSF](https://cloud.acquia.com/a/applications/cb29948e-7604-47d2-a2fe-5268010a4d62)
  * [Dev](https://www.dev-acmsbeta.acsitefactory.com/)
  * [Test](https://www.test-acmsbeta.acsitefactory.com/)
  * [Prod](https://www.acmsbeta.acsitefactory.com/)

## Development and CI Workflow

* Developers checkout a feature branch in a CloudIDE or their development machines, make code commits.
* Developers push their feature branch and open a PR against the 'develop' branch.
* Travis automated tests will run, and if they pass and all peer-review feedback has been implemented, a technical lead will merge the PR.
* This will deploy the merged commits to our ACE integration environment.
* Overnight builds on [acquia/sf-acms](https://github.com/acquia/sf-acms) to deploy the commits to our ACSF development environment.

## Cutting and Deploying Releases

* A release engineer (RE) will create a tag on the final commit in the develop branch for the current release.
* Optionally, they may open a release branch, and cherry pick commits into that branch if it's necessary to omit commits for work that is still in progress. They would then apply the release tag to HEAD of the release branch.
* The RE will then deploy the new tag to the Stage environment in our ACE integration environments, where UAT will take start.
* The RE should then create the release tag on the ACSF integration environment and deploy it to ACSF. UAT will complete there.
* The RE should also create a branch for the release on acquia-cms-project.
* Once UAT is completed, a PR will be issued to merge the release commits (and its' tag) into the 'main' branch. HEAD on 'main' should always represent the most recent `known deployable` state at any given point in time.
* The RE will then deploy the tagged release to Production in both our ACE and ACSF integration environments and confirm our testing sites continue to run as expected.
* The RE will create Github releases on the [main repo](https://github.com/acquia/acquia_cms/releases) and [ACSF repo](https://github.com/acquia/sf-acms/releases).
* Product and the technical lead will work together to create release communications to be distributed within Acquia (process TBD).

## Miscellaneous Release Activities

* Ask the product owner to have a release version created in JIRA, and tag all tickets with the release version.
* Update the release versions list on the [project home page in Confluence](https://confluence.acquia.com/display/ACMS/Acquia+CMS).

## Updating customer applications

* `acquia/acquia-cms-project` is the repository customers should use for their applications. The composer.json for that project will pull in any tagged releases with a simple `composer update`. Similarly, the composer.json for SF-ACMS will pull in releases from ACMS.

## ACMS Release Naming conventions

* Acquia CMS follows [Drupal community release naming conventions](https://www.drupal.org/docs/develop/git/git-for-drupal-project-maintainers/release-naming-conventions).

