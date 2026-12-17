# Deprecated

Orbis Websites is deprecated. This repository is archived and no longer maintained, and no new features, bug fixes, or releases are planned.

## Successor

The [Orbis WordPress Installations](https://github.com/pronamic/wp-orbis-wordpress-installations) plugin manages the WordPress installations we maintain, with the post type `orbis_wp_install`. It links an installation to an Orbis server host for the SSH details and to the subscription, domain name, monitor, SiteGround website and keychains, and exports the inventory for Ansible, WP-CLI and pronamic/wp-updates.

## For current users

1. Install and activate the [Orbis WordPress Installations](https://github.com/pronamic/wp-orbis-wordpress-installations) plugin.
2. Migrate the websites:

   ```sh
   wp orbis-wordpress-installations import-orbis-websites --dry-run
   wp orbis-wordpress-installations import-orbis-websites
   ```

3. Deactivate and delete the Orbis Websites plugin.

The migration merges each website into the installation with the same name, or creates one, and moves the comments. The `orbis_website` posts and their meta are not deleted, they stay in the database.

Existing code and documentation are retained as a historical reference only.
