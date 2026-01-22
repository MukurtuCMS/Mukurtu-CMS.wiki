# Custom migration of taxonomy fields

**Note, this documentation is still in development**

This documentation uses a placeholder `Custom taxonomy`, so anywhere that or a derivative (eg: `custom_taxonomy`) appears in a file or filename, substitute your corresponding taxonomy information.

## Overview
To facilitate the migration of custom taxonomies, we'll create a custom module, with dependencies on specific Mukutu 4 core modules. This custom module will need to be enabled after installing the Mukurtu 4 installation profile but before executing the migration. This may broadly apply to other fields as well. Custom content types, modules, and other development / migrations are not covered here.

## Getting started
1. Create a [new custom module](https://www.drupal.org/docs/develop/creating-modules). For purposes of this documentation, we'll call it `mymukurtu_migrate`.

2. Set up the following directory structure:

```plain
/mymukurtu_migrate
├── /config
│   └── install
├── mymukurtu_migrate.info.yml
└── mymukurtu_migrate.module
```

In our example, we'll add taxonomy reference fields to the Digital Heritage (`digital_heritage`) content type, so we'll need to express a dependency on the `mukurtu_digital_heritage` module in our info file. Your specific needs might vary:

```yaml
name: 'My Mukurtu Migrate'
type: module
description: 'Additional taxonomy migration for Mukurtu 3.x to 4.x.'
core_version_requirement: '^10 || ^11'
package: 'My Mukurtu'
dependencies:
  - 'mukurtu_migrate:mukurtu_migrate'
  - 'mukurtu_digital_heritage:mukurtu_digital_heritage'
```

## Installing necessary configuration entities
Next we'll add config files to the config/install directory to create the configuration entities we need for the target taxonomy vocabularies and fields that we'll migrate our data into.

3. Add `mymukurtu_migrate/config/install/taxonomy.vocabulary.custom_taxonomy.yml`
    - This creates the taxonomy.

```yaml
langcode: en
status: true
dependencies: {  }
name: 'Custom Taxonomy'
vid: custom_taxonomy
description: 'A custom taxonomy to track custom terms.'
weight: 0
new_revision: false
```

4. `mymukurtu_migrate/config/install/field.storage.node.field_custom_taxonomy.yml`
    - This is field storage for our `field_custom_taxonomy` field in the digital heritage items.

```yaml
langcode: en
status: true
dependencies:
  module:
    - node
    - taxonomy
id: node.field_custom_taxonomy
field_name: field_custom_taxonomy
entity_type: node
type: entity_reference
settings:
  target_type: taxonomy_term
module: core
locked: false
cardinality: -1
translatable: true
indexes: {  }
persist_with_no_fields: false
custom_storage: false
```

5. Add `mymukurtu_migrate/config/install/field.field.node.digital_heritage.field_custom_taxonomy.yml`
    - This includes the field in the digital heritage item content type. 
    - You may need to include different or additional content types as well.

```yaml
langcode: en
status: true
dependencies:
  config:
    - field.storage.node.field_custom_taxonomy
    - node.type.digital_heritage
    - taxonomy.vocabulary.custom_taxonomy
id: node.digital_heritage.field_custom_taxonomy
field_name: field_custom_taxonomy
entity_type: node
bundle: digital_heritage
label: 'Custom Taxonomy'
description: ''
required: false
translatable: false
default_value: { }
default_value_callback: ''
settings:
  handler: 'default:taxonomy_term'
  handler_settings:
    target_bundles:
      category: custom_taxonomy
    sort:
      field: name
      direction: asc
    auto_create: true
    auto_create_bundle: ''
field_type: entity_reference
```

6. Add `mymukurtu_migrate/config/install/migrate_plus.migration.mukurtu_cms_v3_terms_custom_taxonomy.yml`
    - This migrates the taxonomy vocabulary and all terms.

```yaml
langcode: en
status: true
dependencies:
  enforced:
    module:
      - mukurtu_migrate
id: mukurtu_cms_v3_terms_custom_taxonomy
class: null
idMap: {  }
field_plugin_method: null
cck_plugin_method: null
migration_tags:
  - 'Mukurtu 3'
migration_group: mukurtu_cms_v3
label: 'Taxonomy Terms - Custom Taxonomy'
source:
  plugin: d7_taxonomy_term
  bundle: custom_taxonomy
process:
  # If you are using this file to build a custom migration consider removing
  # the tid field to allow incremental migrations.
  tid: tid
  langcode: language
  vid:
    plugin: default_value
    default_value: custom_taxonomy
  name: name
  description/value: description
  description/format:
    plugin: default_value
    default_value: basic_html
  weight: weight
  # Only attempt to stub real (non-zero) parents.
  parent_id:
    -
      plugin: skip_on_empty
      method: process
      source: parent
    -
      plugin: migration_lookup
      migration: d7_taxonomy_term
  parent:
    plugin: default_value
    default_value: 0
    source: '@parent_id'
  changed: timestamp
destination:
  plugin: 'entity:taxonomy_term'
migration_dependencies:
  optional:
    - d7_field_instance
include: null
```

## Altering Mukurtu core migration
Next, we need to alter the Mukurtu core migration for Digital Heritage items to map our taxonomy reference fields from our Mukurtu v3 database onto the fields we created in the last section.


7. `mymukurtu_migrate/mymukurtu_migrate.module`
    - This alters the Mukurtu v4 Digital Heritage migration to include a mapping for our custom taxonomy reference field
    - You may need to include different or additional content types as well.

```php
<?php

/**
 * Implements hook_migration_plugins_alter().
 */
function mymukurtu_migrate_migration_plugins_alter(array &$migrations) {
  // Add field_custom_taxonomy process plugin to the digital heritage migration.
  if (isset($migrations['mukurtu_cms_v3_digital_heritage'])) {
    $migrations['mukurtu_cms_v3_digital_heritage']['process']['field_custom_taxonomy'] = [
      'plugin' => 'migration_lookup',
      'migration' => 'mukurtu_cms_v3_terms_custom_taxonomy',
      'source' => 'field_custom_taxonomy',
    ];
  }
}
```

## Enable the module and run the migration
At this point, we're ready to run the migration! Presuming a fresh install of the Mukurtu v4 installation profile, we need to first install our custom module, and then we're ready to run through the migration. Note that at this point, we haven't configured our custom taxonomy fields for display, neither in the Full view display, or in the Default form display. You can take care of that step now, or after the migration is complete. We'll tackle that below.

Visit `/admin/migrate` and follow the directions there.

## Configure the custom taxonomy for display

8. Navigate to Structure > Content Types. Click "Manage form display" next to Digital Heritage, eg. `/admin/structure/types/manage/digital_heritage/form-display`
9. Move your custom taxonomy reference field, in our example "Custom Taxonomy" from the Disabled section into the form. Click Save.
10. Navigate to Structure > Content Types. Click "Manage display" next to Digital Heritage. Then click the tab labeled "Full content".
11. Move your custom taxonomy reference field, in our example "Custom Taxonomy" from the Disabled section into the display. A good spot for fields like this is the "Additional Metadata" field group. Click Save.

## Wrapping up
At this point your custom taxonomy field should be migrated, shown in the Digital Heritage full content display and in the form.

One remaining step is to configure permissions to create and manage the custom taxonomy.