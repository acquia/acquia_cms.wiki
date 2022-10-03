## 2.0.1

- The project: `"ergebnis/composer-normalize"` has been moved to dev-dependencies.
- The legacy Site Studio package management is no longer supported and all legacy site studio packages from acquia_cms modules has been updated according to new site studio package management.
- The following acquia_cms modules has been updated:

Module | Release 
--- | --- 
[acquia_cms_article](https://www.drupal.org/project/acquia_cms_article) | [1.4.0](https://www.drupal.org/project/acquia_cms_article/releases/1.4.0)
[acquia_cms_audio](https://www.drupal.org/project/acquia_cms_audio) | [1.4.0](https://www.drupal.org/project/acquia_cms_audio/releases/1.4.0)
[acquia_cms_common](https://www.drupal.org/project/acquia_cms_common) | [1.5.0](https://www.drupal.org/project/acquia_cms_common/releases/1.5.0)
[acquia_cms_component](https://www.drupal.org/project/acquia_cms_component) | [1.3.3](https://www.drupal.org/project/acquia_cms_component/releases/1.3.3)
[acquia_cms_document](https://www.drupal.org/project/acquia_cms_document) | [1.4.0](https://www.drupal.org/project/acquia_cms_document/releases/1.4.0)
[acquia_cms_event](https://www.drupal.org/project/acquia_cms_event) | [1.4.0](https://www.drupal.org/project/acquia_cms_event/releases/1.4.0)
[acquia_cms_image](https://www.drupal.org/project/acquia_cms_image) | [1.4.0](https://www.drupal.org/project/acquia_cms_image/releases/1.4.0)
[acquia_cms_page](https://www.drupal.org/project/acquia_cms_page) | [1.4.0](https://www.drupal.org/project/acquia_cms_page/releases/1.4.0)
[acquia_cms_person](https://www.drupal.org/project/acquia_cms_person) | [1.4.0](https://www.drupal.org/project/acquia_cms_person/releases/1.4.0)
[acquia_cms_place](https://www.drupal.org/project/acquia_cms_place) | [1.4.0](https://www.drupal.org/project/acquia_cms_place/releases/1.4.0)
[acquia_cms_search](https://www.drupal.org/project/acquia_cms_search) | [1.4.0](https://www.drupal.org/project/acquia_cms_search/releases/1.4.0)
[acquia_cms_site_studio](https://www.drupal.org/project/acquia_cms_site_studio) | [1.4.0](https://www.drupal.org/project/acquia_cms_site_studio/releases/1.4.0)
[acquia_cms_starter](https://www.drupal.org/project/acquia_cms_starter) | [1.3.3](https://www.drupal.org/project/acquia_cms_starter/releases/1.3.3)
[acquia_cms_toolbar](https://www.drupal.org/project/acquia_cms_toolbar) | [1.4.0](https://www.drupal.org/project/acquia_cms_toolbar/releases/1.4.0)
[acquia_cms_tour](https://www.drupal.org/project/acquia_cms_tour) | [2.1.0](https://www.drupal.org/project/acquia_cms_tour/releases/2.1.0)
[acquia_cms_video](https://www.drupal.org/project/acquia_cms_video) | [1.4.0](https://www.drupal.org/project/acquia_cms_video/releases/1.4.0)
[acquia_cms_headless](https://www.drupal.org/project/acquia_cms_headless) | [1.3.0-beta7](https://www.drupal.org/project/acquia_cms_headless/releases/1.3.0-beta7)


## 1.3.3
* Fixed drush command bug.
* Updated Search API module to v1.20.
* Added Full HTML filter format to Acquia CMS Common.
* Update image styles to use 'Focal point scale and crop' effect.
* Fixed compatibility with Drupal 9.3 Standard profile.
* Pinned Default Content Module to 2.0.0-alpha1 and patched to solve install from existing config error.
* Fixed upcoming and past events view display bug.
* Changed no-reply email address.
* Internal CI changes that should not affect users.
* Removed Update Manager module as a requirement.
* Fixed article slider bug.
* Fixed install error related to package imports.
* Changes requiring database updates.

## 1.3.2
* Updates Admin Toolbar to 3.0.
* Updates Entity Clone to 1.0-beta6
* Updates Google Analytics to 3.1.
* Updates Password Policy to 3.0.
* Updates Schema Metatag to 2.2.
* Updates Search API SOLR to 4.2.
* Updates Username Enumeration Prevention to 1.2
* Updates Workbench Email to 2.2.
* Fixed https redirect bug.
* Fixed tags link bug.

## 1.3.1
* Security updates Drupal core to 9.1.13 and 9.2.6.

## 1.3.0
* Added the ability to create custom profiles with individual Acquia CMS component modules. Acquia CMS or a custom profile can be installed without Site Studio enabled and implement a custom theme, keeping all other Acquia CMS features.
*Acquia CMS components now available individually.
*Added a template for creating custom themes with Acquia CMS.

## 1.2.8
* Security updates Admin Toolbar to require at least 2.5.

## 1.2.7
* Security updated Drupal core to require 9.1.12 or 9.2.4.

## 1.2.6
* Update Moderation Dashboard to 1.0.0-beta3.
* Add support for PHP 8.
* Internal testing changes.
* Update included Starter Module video.

## 1.2.5
* Security updated to Drupal 9.2.2
* Update Site Studio to 6.6.0
* Internal telemetry and test improvements.
* Fixed Content Hub UI bug in Acquia CMS.

## 1.2.4
* Updated Acquia Search to 3.0.3.
* Bug fixes.
* Improved video previews in CKEditor.
* New Wizard UI for setting up Acquia CMS.
* Fixed Image style display bugs.
* Drush command improvements.
* Improved install times.

## 1.2.3
* Security updated Drupal core to 9.1.9.

## 1.2.2
* Updated Facets to the latest secure release.
* Updated Acquia Site Studio to 6.5.1.

## 1.2.1
* Added Acquia Content Hub.
* Updated Drupal Core to 9.1.8.

## 1.2
* Updated acquia/cohesion to 6.5.
* Security updated Drupal core to 9.1.7.
* Bug fixes and styling improvements.

## 1.2-rc1
* Updated acquia/cohesion to 6.5.
* Security updated Drupal core to 9.1.7.
* Bug fixes and styling improvements.

## 1.1
* Pins acquia/cohesion to 6.4.3, breaking change in 6.5.