## 10 April 2020: CKEditor 4.14 and Drupal CKEditor modules

This document summarizes what we have learned about security vulnerabilities
in CKEditor 4 and the Drupal 7 CKEditor module, which came to light when we
were alerted to a [Drupal security advisory](https://www.drupal.org/sa-contrib-2020-007)
by Jemma Ku, and the actions we have taken with A11yFirst in response.

It appears that there was not only a security vulnerability in the Drupal 7
CKEditor module, but CKEditor itself contained two vulnerabilities, which
were patched in CKEditor 4.14, the latest version as of this writing, released
on Mar. 4, 2020. See [ckeditor4/CHANGES.md](https://github.com/ckeditor/ckeditor4/blob/major/CHANGES.md).

### What we have done
* We have tested all five of the A11yFirst plugins with CKEditor 4.14 and have
  not uncovered any problems with them.
* We have created a new distribution based on CKEditor 4.14, with its two security updates.
* We have uploaded new versions of all five A11yFirst plugins to the [CKEditor Add-ons site](https://ckeditor.com/cke4/addons/plugins/all).


### What we recommend others should do
Regarding actions which should be taken by users of CKEditor and A11yFirst, I
believe they fall into the following use cases:

1. Users of CKEditor 4

   * Upgrade to CKEditor 4.14.

1. Users of the Drupal CKEditor module (most Drupal 8 users, some Drupal 7
   users)

   * Upgrade the Drupal 7 CKEditor module (see
     https://www.drupal.org/sa-contrib-2020-007).

   * We have not been able to uncover any Drupal documentation on security
     patches for the CKEditor module in Drupal 8. You will need to verify that
     any Drupal CKEditor module updates are based on CKEditor 4.14 or higher
     when they become available.

1. Users of the Drupal CKEditor module in conjunction with A11yFirst plugins
   (any or all)

   * This would only apply to Drupal 8, as the A11yFirst module that Jon
     Gunderson has created only works with version 8.

   * Upgrade the CKEditor module for Drupal 8 if and when it becomes available
     (see above).

   * A11yFirst plugins do not necessarily need to be updated. The A11yFirst
     Help plugin is the only A11yFirst plugin that has a version number encoded
     internally, and it has been updated to v1.2.4. This is the only change we
     have made to *any* of the A11yFirst plugins.

1. Users of the A11yFirst distribution editor (outside of Drupal)

   * Upgrade to A11yFirst v1.2.4, at https://github.com/a11yfirst/distribution/releases,
     which includes our customized version of CKEditor 4.14.

1. Users of the A11yFirst plugins outside of Drupal or our GitHub distribution

   * No action is needed other than upgrading CKEditor to version 4.14.
     [Upgrading the A11yFirst plugins to v1.2.4](https://ckeditor.com/cke4/addons/search/plugins/a11yfirst)
     is optional.
