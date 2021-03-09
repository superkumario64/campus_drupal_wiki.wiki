## How to add a user to the custom upstream
The file `/install/database/install.sql` is installed when a site in pantheon is created. This database dump contains the list of users and their hashed passwords that get created by default when a site is created. To add to the list of default admins follow these steps:
1) In a development environment make sure the database has the latest install.sql dump loaded. `drush sql-cli < /code/install/database/install.sql` (Note: if using pantheon remote dev, you can create a temporary site the upstream to get an environment with an up-to-date database)
2) In the drupal site, click `people -> Add user` and add the user. Have the user set their password. (this will be their default password whenever a new site in pantheon is created)
3) Point your browser to /admin/config/development/backup_migrate, hit the “Backup Now” button, and it will download.
4) On Pantheon, go to the “Database/Files” tab, click on “Export”, and download
    * Important Note: for some reason, Pantheon will serve you a `.sql` file but it’s actually a `.sql.gz` file. Simply rename it to `.gz` and decompress it to a valid `.sql` file.
5) Replace the `/install/database/install.sql` make sure the name and path are the same. Otherwise the pantheon quicksilver script (/web/private/scripts/import_database.php) will not install the sql file on site create.

## How to remove an admin user

Because database content will not be pushed out through our ci/cd to test and production sites, we cannot do the same process to remove an admin user. If there are only a few sites, an existing admin could go and cancel the user on each server. If there are hundreds of sites, this process would not be feasible. A terminus command such as `terminus remote:drush --progress -- campus-directory-dev.dev user-cancel akrepel` could be used in a script to loop through each site and cancel that users account.