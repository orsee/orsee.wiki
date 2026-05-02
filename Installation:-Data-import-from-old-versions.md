
### Data import from older ORSEE versions

#### Introduction

ORSEE provides data import scripts to move data from an older ORSEE database into a freshly installed ORSEE system.

Since ORSEE 3.4.0, there are two main import paths:
  * import from ORSEE versions `3.0.0` to `3.3.x` into ORSEE `>=3.4.0`
  * import from ORSEE versions `<3.0` into ORSEE `>=3.4.0`

For normal upgrades within ORSEE 3, the standard path is usually to upgrade the code and let ORSEE run the automatic database updates via `dbupdates.php`. The data import path is useful when you want to set up a fresh ORSEE installation, configure it cleanly, and then import data from an old database. This can be especially helpful for larger upgrades where you want to revise design, menus, public pages, participant profile fields, and other configuration before switching production use to the new system.

There are two typical migration strategies.

With closed down system:
  * You stop the old system.
  * You install the new ORSEE in a different folder and with a different database.
  * You configure the new ORSEE.
  * You prepare the data import.
  * You import the data from the old ORSEE.
  * You check that all data has been correctly imported. If not, you adapt the import configuration and repeat the import.
  * You do further configurations, based on the imported data.
  * You start the new system, for example by copying it over the old system or by switching the webserver configuration.

With uninterrupted old system:
  * You install the new ORSEE in a different folder and with a different database.
  * You configure your design, admin and public menu, participant profile fields and form.
  * You disable regular tasks for the new ORSEE. This prevents the new system from sending emails or running automated processes while the old production system is still running.
  * You prepare the data import.
  * You run an initial data import.
  * You check that all data has been correctly imported. If not, you adapt the import configuration and repeat the import.
  * You finish configuration and test the new system.
  * Once you are ready to go, stop the old production ORSEE.
  * Run a refresher data import to update the operational data from the old system.
  * Start the new system.

This way you can work with imported data in the new system while the old system continues to run, and then refresh the data shortly before switching over.

For imports from ORSEE `3.0.0` to `3.3.x`, the initial import can be done as `full bootstrap` import, and the final refresher import can be done as `operational` import.

For imports from ORSEE `<3.0`, the initial import can be done with the `all` option, and the final refresher import can be done with the `participation` option.

#### Before you import

Before you import data from an old ORSEE version, do the following:

  * Install the new ORSEE version, including the database, by following the installation instructions in this wiki.
  * Configure `/config/settings.php`.
  * Review Options/[General settings](Online-configuration%3A-System-setup#general-settings) and Options/[Default values](Online-configuration%3A-System-setup#default-values). These settings are not imported.
  * Disable regular tasks in the new system if the old production system is still running.
  * Create all languages in the new system that you want to use. Languages that do not exist in the target system cannot be imported.
  * Configure the [Participant profile fields](Online-configuration%3A-Participant-profile-fields) that you would like to use. The import scripts do not create new participant profile fields (columns in the MySQL or_participants table).
  * Configure the public and admin menu, and create the richtext pages you want to use, if you plan to import old public content into these pages.
  * Review participant states, experiment participation states, experiment types, laboratories, payment types, budgets, mailboxes, event categories, and upload categories, depending on the import path and import mode you choose.
  * Go to Options/Prepare data import and generate the import configuration code.
  * Copy the generated configuration code into the appropriate import script.

The import scripts are command-line scripts. They cannot be executed from the browser.

The source database must be different from the target database configured in `/config/settings.php`.

#### Choosing the import path

In Options/Prepare data import, ORSEE asks from which version you want to import data:

  * `versions from 3.0.0 to 3.3.x`
  * `versions <3.0`

ORSEE also asks from which database the data should be imported.

The preparation tool tries to check whether the selected database looks like the selected ORSEE version. If the selected database does not match the selected import path, ORSEE shows a warning. This is only a plausibility check, but you should take such warnings seriously and check that you selected the correct source database and version range.

### Import from ORSEE 3.0.0 to 3.3.x

For imports from ORSEE `3.0.0` to `3.3.x`, use:

<code>install/data_import/data_import_orsee3.php</code>

This import path has two modes:
  * `full bootstrap`
  * `operational`

#### ORSEE3 full bootstrap import

Use `full bootstrap` when you set up a fresh ORSEE system and want to import most setup and operational data from the old ORSEE database. This can either be the only import, if the old system is stopped, or the first import while the old production system continues to run.

Before a full bootstrap import, the new ORSEE system should already have:
  * the target languages created,
  * the participant profile/MySQL columns created,
  * the public and admin menu configured,
  * richtext target pages created for old public content that should be imported.

A full bootstrap import imports:
  * experiment types,
  * subpools,
  * participant statuses,
  * experiment participation statuses,
  * budgets,
  * payment types,
  * laboratories,
  * event categories,
  * file upload categories,
  * email mailboxes,
  * admin types, if they do not exist yet,
  * admin accounts, if they do not conflict with existing admin accounts,
  * language symbols,
  * date/time formats,
  * taxonomy language rows,
  * FAQs,
  * mapped public content into target richtext items,
  * participants,
  * participant log,
  * experiments,
  * sessions,
  * participation history,
  * events,
  * uploaded files,
  * saved and permanent queries,
  * admin log,
  * cron log,
  * experiment-specific mail texts,
  * optionally the email archive of the email module.

A full bootstrap import does not import:
  * general/default options (`or_options`),
  * participant profile field definitions,
  * participant profile form layouts,
  * public/admin menu configuration.

During preparation of a full bootstrap import, ORSEE asks for:
  * participant profile field mappings,
  * admin account conflict handling,
  * mappings from old public content items to target richtext items,
  * whether emails for the email module should be imported.

Non-conflicting admin accounts are imported automatically. If an admin ID or admin username conflicts with an existing admin account in the target system, ORSEE asks whether the old account should be mapped to an existing admin account or imported as a new admin account.

Old public content is imported only when you map it to an existing richtext item in the target system. This allows you to create the target menu/page structure first and then import old public page content into the appropriate richtext pages.

#### ORSEE3 operational import
Use `operational` when the new ORSEE system is already fully configured and you want to refresh operational data from an old ORSEE3 system, typically shortly before switching production use to the new system.

Before an operational import, the new ORSEE system should already be fully configured. This includes:
  * profile fields,
  * profile layouts,
  * menus,
  * public content/richtext pages,
  * languages,
  * subpools,
  * participant statuses,
  * experiment participation statuses,
  * experiment types,
  * experiment classes,
  * laboratories,
  * event categories,
  * upload categories,
  * payment types,
  * budgets,
  * mailboxes,
  * relevant General Settings and Default Values.

An operational import imports or refreshes:
  * participants,
  * participant log,
  * experiments,
  * sessions,
  * participation history,
  * events,
  * uploaded files,
  * saved and permanent queries,
  * admin log,
  * cron log,
  * admin accounts, if they do not exist yet,
  * experiment-specific mail texts,
  * missing experiment classes,
  * copied budgets and mailboxes, if configured,
  * optionally the email archive of the email module.

An operational import does not import:
  * general/default options (`or_options`),
  * public content,
  * FAQs,
  * participant profile field definitions,
  * participant profile form layouts,
  * menu configuration,
  * language symbols,
  * date/time formats.

Instead, operational import maps old configuration values to existing target configuration values.

During preparation of an operational import, ORSEE asks for mappings for:
  * participant profile fields,
  * admin account conflicts,
  * subpools,
  * participant statuses,
  * experiment participation statuses,
  * experiment types,
  * experiment classes,
  * laboratories,
  * event categories,
  * file upload categories,
  * payment types,
  * budgets,
  * mailboxes,
  * whether emails for the email module should be imported.

Budgets and mailboxes can either be mapped to existing target items or imported as new items.

### Import from ORSEE versions <3.0

For imports from ORSEE versions `<3.0`, use:

<code>install/data_import/data_import_orsee2.php</code>

This import path has two modes:
  * `all`
  * `participation`

The ORSEE2 import path is mainly relevant for very old ORSEE installations. ORSEE 3.0.0 introduced substantial database and code changes, so the import script transforms some older data structures into the newer ORSEE data model.

#### ORSEE2 all import

Use `all` for the first import from an ORSEE2 system.

The `all` import imports:
  * admin accounts where the username does not yet exist in the new system,
  * admin log,
  * custom admin types that do not yet exist in the new system,
  * cron log,
  * experiments,
  * old non-session lab bookings into the events table,
  * selected language items for experiment classes, experiment invitation mails, and laboratories,
  * language items for mapped profile fields of select/radio type,
  * participants,
  * sessions,
  * participant log,
  * participation history,
  * uploaded files and uploaded file data,
  * last enrollment dates derived from imported session registrations.

The `all` import does not import:
  * general/default options (`or_options`),
  * regular task definitions,
  * HTTP sessions,
  * bulk mail texts,
  * public content,
  * FAQs,
  * subpools directly,
  * experiment types directly,
  * default email templates,
  * date/time formats,
  * general language symbols.

Subpools and experiment types from the old system are mapped to the subpools and experiment types configured in the new system.

#### ORSEE2 participation import

Use `participation` when you already ran an initial `all` import and want to refresh participation data from the old ORSEE2 system shortly before switching to the new system.

The `participation` import imports or refreshes:
  * admin log,
  * cron log,
  * experiments,
  * old non-session lab bookings into the events table,
  * participants,
  * sessions,
  * participant log,
  * participation history,
  * last enrollment dates derived from imported session registrations.

The `participation` import does not import admin accounts, admin types, selected language items, or uploaded files.

#### ORSEE2 mappings

During preparation of an ORSEE2 import, ORSEE asks for:

  * how old participant properties `deleted` and `excluded` should be mapped to current participant statuses,
  * how old participation properties `shownup` and `participated` should be mapped to current experiment participation statuses,
  * how old participant profile fields should be mapped to current profile fields,
  * how old subpools should be mapped to current subpools,
  * how old experiment types should be mapped to current experiment types.

The old ORSEE2 participant form differs from the current ORSEE participant profile system. Therefore you should carefully review the profile field mappings before running the import.

### Preparing import

The import script needs to know how fields and IDs in the old database relate to fields and IDs in the new database. ORSEE provides a preparation tool for this.

In the administration area, go to:

<code>Options -> Prepare data import</code>

The tool will ask you for the old ORSEE version range, the source database, and the required mappings/options. At the end, it shows PHP configuration code.

Copy this generated configuration code into the appropriate file:

For ORSEE `3.0.0` to `3.3.x` imports:

<code>install/data_import/data_import_orsee3.php</code>

For ORSEE `<3.0` imports:

<code>install/data_import/data_import_orsee2.php</code>

Paste the code into the configuration section at the top of the file, between the markers shown there.

### Running the import

Run the import from the command line.

For ORSEE `3.0.0` to `3.3.x` imports:

<code>
cd install/data_import
php data_import_orsee3.php
</code>

For ORSEE `<3.0` imports:

<code>
cd install/data_import
php data_import_orsee2.php
</code>

The script will inform you about its progress. It may take quite a while to import the data if your old database is large.

The import scripts always import into the database configured in `/config/settings.php`. The source database is the old database selected in the preparation tool and written into the import configuration code.

The source database and target database must be different.

### Re-running imports

It is often useful to run imports more than once.

For example, when using the fresh install path while the old production system continues to run, you may first run a `full bootstrap` or `all` import, then configure and test the new system, and finally run a refresher import shortly before switching over.

For ORSEE3 imports, the `operational` mode is designed for this refresher step. Core operational tables are replaced on every import run, while logs are appended only if the same log entry is not already present.

For ORSEE2 imports, the `participation` mode can be used for the final refresher import.

If you include the email archive in an import, be aware that this data can be large and may contain sensitive information. Importing emails is therefore optional.

### After importing

After running the import, review the new system carefully.

In particular:

  * Review admin users. Disable accounts that should not have access anymore.
  * Ask admin users to update their passwords where appropriate.
  * Review admin types and user privileges.
  * Review participant profile fields and check whether imported participant data appears correctly.
  * Review subpools, participant statuses, experiment participation statuses, experiment types, laboratories, budgets, payment types, mailboxes, event categories, and upload categories.
  * Review public pages, richtext content, and menu items.
  * Review FAQs if they were imported.
  * Review language symbols and date/time formats if they were imported.
  * Review email templates and experiment-specific mail texts.
  * Test participant login/profile/enrollment workflows.
  * Test admin workflows for experiments, sessions, participant lists, mail queue, and statistics.
  * Re-enable regular tasks only when the new system is ready to take over production use.

If you are switching over from a running production system, stop the old system before the final refresher import, run the refresher import, then start the new system.



