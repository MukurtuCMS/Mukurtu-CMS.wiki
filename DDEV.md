 # Working with DDEV for local migration and development testing

**Note: This information is only for testing purposes. We DO NOT recommend this for use with production content.**

## 1) Prepare Mukurtu 3 resources

There are two example files referenced throughout this documentation. You will replace these with your own named files:

1. `name_of_v3_site` is the complete root directory of the Mukurtu 3 site to be migrated.

2. `my_v3_db.sql` is the dumped/exported SQL database of the Mukurtu 3 site to be migrated.

### Download the Mukurtu 3 directory

You will need the complete directory of the Mukurtu 3 site so that the media assets and other components can be migrated into Mukurtu 4.

**Reclaim Hosting**

If you are using Reclaim Hosting...

1. Log into the cPanel, and select the "File Manager" tool.

    ![cPanel](embeds/ddev_cpanel_filemanager.png)

2. Locate the root directory of the Mukurtu 3 site. It will usually be identified by it's domain name, and will usually either be in the main folder, or located within the `public_html` directory.

3. Select (do not open) the root directory, and choose "Compress". The compression type does not matter. Select "Compress files".

    ![File manager](embeds/ddev_filemanager_list.png)

    ![File manager compress prompt](embeds/ddev_compress.png)

4. Close the results window.

    ![File manager compress prompt](embeds/ddev_compression_results.png)

5. Locate the compressed file in the same directory and select "Download". Name it something like `name_of_v3_site` and save it somewhere you can locate easily.

    ![File manager download](embeds/ddev_zip.png)

### Export/dump the Mukurtu 3 database

You need to dump the SQL database from your Mukurtu 3 site so that the contents can be migrated into Mukurtu 4. 

**From a terminal**

That is usually done with a command like `export-db -f db_filename_here.sql` from the project root in a terminal.

**Reclaim Hosting** 

If you are using Reclaim Hosting...

1. Log into the cPanel, and select the "My Apps" tool.

    ![cPanel](embeds/ddev_cpanel_myapps.png)

2. Find the site, and select "Edit".

3. Select "Settings" and then "Database". Make note of the "Database Name".

    ![app settings](embeds/ddev_app_settings.png)

4. Return to the cPanel and select the "Backup" tool.

    ![cPanel](embeds/ddev_cpanel_backup.png)

5. Click on the database you identified earlier to download it as a `.sql.gz` file. Save it somewhere you can locate easily.

    ![Backup](embeds/ddev_backup.png)

## 2) Install Mukurtu 4

1. [Install Mukurtu with DDEV](https://github.com/MukurtuCMS/Mukurtu-CMS?tab=readme-ov-file#install-mukurtu-with-ddev)

2. [Set up private files](https://github.com/MukurtuCMS/Mukurtu-CMS?tab=readme-ov-file#set-up-private-files)

3. Configure database settings

While you have `/web/sites/default/settings.php` open, find the section "Database settings" and replace what's there with the following:

    ```
    $databases = [];
    $host = "db";
    $port = 3306;
    $driver = "mysql";
    $databases['migrate']['default'] = [
        'database' => 'name_of_v3_site',
        'username' => 'root',
        'password' => 'root',
        'host' => $host,
        'port' => $port,
        'driver' => $driver,
        'prefix' => '',
        'collation' => 'utf8mb4_general_ci',
    ];
    ```

**Note that `name_of_v3_site` must match the directory name of the Mukurtu 3 site you downloaded earlier.

## 3) Place Mukurtu 3 directory into Mukurtu 4 environment

1. Place the Mukurtu 3 folder you prepared earlier within the `web` directory of your Mukurtu 4 DDEV project. This must match the `name_of_v3_site` provided in the database settings.

This will look like `/ddev/mukurtu4/web/name_of_v3_site`

## 4) Import Mukurtu 3 database

1. Locate the Mukurtu 3 database you prepared earlier. You can place it in the Mukurtu 4 DDEV project root for ease of reference, or just make note of it's path. Extract the `.sql.gz` file so that the `.sql` file is accessible. It will be something like `my_v3_db.sql`.

2. In a terminal open to the root of the Mukurtu 4 DDEV project, run:
`ddev import-db --database=<v3 site name> --file=<db name.sql>`

Note: don't forget the `--database=name_of_v3_site` part! It should match what you entered in the database settings above If you don't specify this, the command will overwrite the default "db" database, which is bad since that's your v4 database! If you wipe that, you won't be able to run a migration. We need a v3 and a v4 database side by side in order for it to work.

If you placed the database file in your Mukurtu 4 DDEV project root, it would look something like:

`ddev import-db --database=my_v3_site --file=my_v3_db.sql`

Note: .sql is only one possible format you can have for the dump file. Run `ddev import-db --help` to get a full list of accepted formats.

## 5) Run the Mukurtu 4 migration

1. Log in to the Mukurtu 4 site.

2. Navigate to `/admin/content` and delete the "Mukurtu Homepage" item. 

    ![Screenshot of content view](embeds/ddev_homepage.png)

3. At the v4 dashboard, follow the "Migrate from Mukurtu CMS version 3" link, or just visit <your ddev site domain>/admin/migrate :

For example, the url on my v4 site is https://mukurtu4dev.ddev.site/admin/migrate

You'll see a page called "Migrate from Mukurtu CMS version 3":

Looking at the preparation steps, we've already taken care of access to the database and the v3 file directory. 

You don't need to put the site into maintenance mode, that's for production sites. Assuming you're just doing development, it's safe to ignore this step.

Hit "Continue" once you're ready.

4. Migrate source config

This page has two config options for the migrate source that we need to set: the source connection and the source files file path:

- The source connection should be autoselected to migrate because of the database settings we put into settings.php earlier, but if it isn't, set it to migrate .
- In the Source files section, set the "Document root for public files" field to this: /var/www/html/web/<name of your mukurtu3 project>

For example, I put /var/www/html/web/mukurtu3dev here since my v3 ddev project is called mukurtu3dev .
Recall this is the path to the local copy of the v3 project in our v4 project.
DO NOT forget the beginning forward slash or you will have problems!!
That's all! You're safe to hit "Review migration".

5. Migration review
This page shows you a table of all the stuff that will be migrated. Give it a look over to make sure it's what you expect, then hit "Begin migration".

6. Migration results

This page tells you the result of the migration. It will tell you all the types of content it migrated and how many items of those types were migrated. It will also tell you if any errors occurred during migration further down in the Migration Failures and Warnings section:

7. Run a cache clear

### Common migration errors:

"File does not exist" errors: "Migration mukurtu_cms_v3_file_private: Source ID 2: mukurtu_cms_v3_file_private:uri:file_copy: File '/var/www/html/web/mukurtu3dev/sites/default/files/private/atoms/audio/testaudio.mp3' does not exist"

- The local v3 project copy does not contain the file testaudio.mp3 . To resolve the error, copy the file to your project's web/<your mukurtu 3 project>/sites/default/files/private/atoms/ directory in the appropriate file type folder (e.g., /audio for audio files, /image for image files, etc.)

### In between migrations...

Often when testing migration stuff, you'll need to run migrations over and over to get them right. You must clear the v4 database every time you want to run a migration. You can do this with the command ddev drush sql-drop -y . This drops all tables in the default db db , which is our v4 db.

## 6) Clean up

After completing the migration:

1. Verify that content and media are displaying as expected.

2. Move the Mukurtu 3 database and directory out of the Mukurtu 4 project.

3. Verify content and media again.