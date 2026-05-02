### General installation

The basic installation of ORSEE is straightforward:
  * Download ORSEE,
  * unpack the files into your webserver path,
  * create and import the database,
  * copy and edit the main configuration file,
  * login and complete the online configuration.

After that, you use the online configuration pages to configure and customize your system.

Detailed installation notes are also included in the ORSEE package in
<code>install/INSTALL.howto</code>

If you upgrade from an older ORSEE version, also read
<code>install/UPGRADE.howto</code>
before starting.

#### Prerequisites

ORSEE requires:
  * a webserver, Apache preferred,
  * PHP 8 or newer, both for the webserver and on the command line,
  * the PHP extensions `pdo_mysql`, `mbstring`, `gd`, `json`, `filter`, `session`, `openssl`, and `curl`,
  * MySQL/MariaDB 8 or newer,
  * access to cron jobs for regular background tasks,
  * optionally, `webalizer` if you want to use web traffic analysis.


#### Basic installation

Download the ORSEE source code from ORSEE's GitHub page or via the ORSEE website at http://www.orsee.org. Unpack the archive in your webserver path. If needed, rename the directory, for example:

<code>mv orsee-3.4.x yourdirname</code>

Then change to the `install` directory:

<code>cd yourdirname/install</code>

Create a MySQL/MariaDB database and database user. For example:

<code>mysql</code>

<code>CREATE DATABASE orseedbname DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;</code>

<code>CREATE USER 'orseedbusername'@'localhost' IDENTIFIED BY 'orseeuserdbpassword';</code>

<code>GRANT ALL PRIVILEGES ON orseedbname.* TO 'orseedbusername'@'localhost';</code>

<code>FLUSH PRIVILEGES;</code>

<code>quit</code>

Import the default database structure:

<code>mysql orseedbname -uorseedbusername -porseeuserdbpassword &lt; install.sql</code>

Install the crontab file `crontab-for-orsee`. Edit the paths and schedule in this file to match your installation. then install it with:
<code>crontab crontab-for-orsee</code>

Copy the example configuration file to the `config` directory:
<code>cp settings-dist.php ../config/settings.php</code>

Then edit
<code>config/settings.php</code>

and enter your server, database, email, security, and path settings. See [The main configuration file](Installation%3A-The-main-configuration-file) for details.

If you use webalizer, make sure that the `usage` directory is writable by the user under which the cron job is running. The webalizer output will be saved there.

Then browse to the administration area of your ORSEE installation. The URL should look similar to:
<code>http://&lt;your-server-url&gt;/&lt;your-orsee-directory&gt;/admin</code>

Login with:
  * username: `orsee_install`
  * password: `install`

#### Post-installation

After the first login, complete at least the following steps before opening the system to users:
  * Change the default password of user `orsee_install`.
  * Change the email address of user `orsee_install` in Options/User management.
  * Review Options/[General settings](Online-configuration%3A-System-setup#general-settings).
  * Review Options/[Default values](Online-configuration%3A-System-setup#default-values).
  * Change the `System support email address`, otherwise outgoing system emails may appear to come from `orsee.org` or may not be sent correctly.
  * Create and edit participant profile fields. See [Participant profile fields](Online-configuration%3A-Participant-profile-fields).
  * Configure the participant profile layout and activate it.
  * Edit the public and admin menu in Options/Communication and site content.
  * Edit richtext pages, such as the public welcome page, rules, privacy policy, legal notice/impressum, contact page, and admin main page.
  * Edit FAQs and email templates.
  * Enable and configure Options/Regular tasks.
  * Edit Options/User types and privileges.
  * Create administrator accounts.
  * Create laboratories, subject pools, experiment types, and experiment classes.
  * Review Options/Participant states and Options/Experiment participation states.
  * Select installed languages and public languages.
  * Review date/time formats and language symbols if you use languages other than the defaults.

You may also want to create your own visual style. Styles are located in the `style` directory. To create a new style, copy an existing style directory, for example:
<code>cd style</code>
<code>cp -r orsee mystyle</code>

Then edit the files in the new style directory:
  * `orsee.css`
  * `orsee_header.php`
  * `orsee_footer.php`
  * `colors.json`

Colors can also be edited in Options/[Colors](Online-configuration%3A-System-setup#colors). Select your style in Options/[General settings](Online-configuration%3A-System-setup#general-settings). See [Styles](Installation%3A-Styles) for details.

After completing the setup, the system is ready to start.

#### Upgrading from older ORSEE versions

If you upgrade an existing ORSEE system, read
<code>install/UPGRADE.howto</code>
and the Wiki page [Data import from old versions](Installation%3A-Data-import-from-old-versions).

Since ORSEE 3.1.0, there are two general upgrade paths.

##### Fresh install and data import
You install a fresh ORSEE system with a new database, configure the basics, and then import data from the old database. This path is useful if you want to rebuild the system cleanly, review configuration carefully, or keep the old production system running while preparing the new one.

The general procedure is:
  * Install the new ORSEE version as described above.
  * Configure design, admin and public menu, participant profile fields, and participant profile layout.
  * Prepare the data import in Options/Prepare data import.
  * Run the appropriate import script from `install/data_import/`.
  * Finish configuration and test the system.
  * If the old production system kept running during setup, run an operational refresher import shortly before switching to the new system.

##### Code upgrade and automatic database update
You replace the old ORSEE code with the new ORSEE code, either via git or by copying the new release files over the old code. Then compare your existing `config/settings.php` with the new `install/settings-dist.php` and copy over any missing settings.

Upon first access to the administration area, ORSEE checks the database version and runs automatic database updates where possible. The upgrade results are recorded in Statistics/Experimenter actions.

It is strongly recommended to test this procedure first on a copy of your system and a copy of your database. Once the test worked, you can repeat the process on the production system. During the production upgrade, stop the public site in Options/General settings and, if needed, stop admin access with `$settings__stop_admin_site` in `config/settings.php`.

ORSEE 3.4 also introduces the move from MyISAM to InnoDB database tables. This conversion is not run automatically by `dbupdates.php`. For existing systems, run the provided conversion script manually as described in `install/UPGRADE.howto`.

The file
<code>install/CHANGELOG</code>
keeps loose track of code and database changes between versions.

### Git
An alternative to downloading the ORSEE release package is using [git](https://git-scm.com) to clone the repository at [https://github.com/orsee/orsee/](https://github.com/orsee/orsee/). This also simplifies keeping ORSEE up to date, since you can switch to new ORSEE versions directly from the repository.

### Docker
If you are familiar with Docker: Mat Tolhurst has shared his [Docker image for ORSEE](https://github.com/matthewtolhurst/orsee-container).

