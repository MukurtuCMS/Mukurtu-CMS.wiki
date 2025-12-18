# Custom migration of taxonomy fields

**Note, this documentation is still in development**

This documentation uses a placeholder `Custom taxonomy`, so anywhere that or a derivative (eg: `custom_taxonomy`) appears in a file or filename, substitute your corresponding taxonomy information.

## Overview
There are multiple files that need to be created and edited in the Mukurtu 4 codebase to enable a custom migration of a taxonomic field. This may broadly apply to other fields as well. Custom content types, modules, and other development is not covered here.


1. `modules/mukurtu_core/config/install/taxonomy.vocabulary.custom_taxonomy.yml`
    - This creates the taxonomy.
    - This must be done pre-migration.

2. `modules/mukurtu_digital_heritage/config/install/field.field.node.digital_heritage.custom_taxonomy.yml`
    - This includes the field in the digital heritage item content type. 
    - You may need to include different or additional content types as well.
    - This must be done pre-migration.

3. `modules/mukurtu_digital_heritage/config/install/field.storage.node.field_custom_taxonomy.yml`
    - This controls the field data in the digital heritage items.
    - This must be done pre-migration.

4. `modules/mukurtu_digital_heritage/config/install/core.entity_form_display.node.digital_heritage.default.yml`
    - This includes the field in the digital heritage item create/edit form. 
    - You may need to include different or additional content types as well.
    - This could also be done in-site after migration.

5. `modules/mukurtu_digital_heritage/config/install/core.entity_view_display.node.digital_heritage.full.yml`
    - This includes the field in the basic digital heritage item display. 
    - You may need to include different or additional content types as well, and/or in different display modes.
    - This could also be done in-site after migration.

6. `modules/mukurtu_migrate/config/install/migrate_plus.migration.mukurtu_cms_v3_terms_custom_taxonomy.yml`
    - This migrates the taxonomy.
    - This must be done pre-migration.
    
7. `modules/mukurtu_migrate/config/install/migrate_plus.migration.mukurtu_cms_v3_digital_heritage.yml`
    - This migrates digital heritage items and the field data.
    - You may need to include different or additional content types as well.
    - This must be done pre-migration.

8. `mukurtu.install`
    - This sets user permissions to create and manage the taxonomy.
    - This could also be done in-site after migration.