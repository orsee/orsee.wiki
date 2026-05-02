
The main configuration file where you have to set up a couple of variables is
 
<code>/config/settings.php</code>

The first setting in this file regards the PHP error reporting level in ORSEE. Per default, it is set to 

<code>error_reporting(E_ALL & ~E_NOTICE);</code>

which implies that PHP notices will not be shown, while warnings and errors are still reported. On a development system, you may consider setting this to

<code>error_reporting(E_ALL);</code>

so that any kind of note or warning will be shown. On a production system, you should normally make sure that PHP errors are written into an `error_log` file on your server rather than displayed on public pages. You can configure this in your PHP/server configuration.

In the following we will explain the remaining variables. In PHP, these variables are set by the command:

<code>$varname="value";</code>

The quotation marks should be used for all text entries.

### Server settings

`$settings__root_to_server`: Specify the full absolute path to your webserver's document root, starting with `/` and ending with your webserver's document directory. Do not add a trailing slash.

`$settings__root_directory`: This is the relative path from your server's document root (see above) to ORSEE's root directory. The string has to start with a `/` if ORSEE is located in a sub-directory, and to be empty if it resides in the document root itself. Do not add a trailing slash.

`$settings__server_url`: Fill in the URL to the document root directory of your webserver, without `http://` or `https://` and without a trailing slash.

`$settings__server_protocol`: Fill in the protocol by which your system should be accessed, either `http://` or `https://`. 

Note that the web address of the ORSEE system is calculated by concatenating the strings `$settings__server_protocol`, `$settings__server_url` and `$settings__root_directory`.

### Database configuration

`$site__database_host`: The host your database is running on. When on the same computer, it's `localhost`.

`$site__database_port`: The port on your host on which MySQL is listening. MySQL's default is `3306`, you don't have to set this if you are using the default.

`$site__database_database`: The name of the database of your recruitment system.

`$site__database_admin_username`: The username to access the database.

`$site__database_admin_password`: The password to access the database.

`$site__database_type`: The database type. Currently we only support `mysql`.

`$site__database_table_prefix`: By default, all tables in the ORSEE database start with the prefix `or_`. If you want to use different table names, change the table names in the database and then set this variable to your new prefix. This way, you can run two different ORSEE systems within the same database (though that's not recommended, it is much better to use separate databases).

### SSL connection to external databases

If your MySQL database is hosted on a different server than the webserver and your ORSEE installation, then you might want to connect to that database using an encrypted SSL connection. In that case, you need to set a number of additional variables for the database connection which will then be used by ORSEE in any connection attempts.

`$site__database_use_ssl`: Set to `true` to use an SSL connection.

`$site__database_ssl_key`: The path name to the client's (i.e., your web server's) private key file.

`$site__database_ssl_cert`: The path name to the client's (i.e., your web server's) public key certificate file.

`$site__database_ssl_ca`: Path name to the Certificate Authority (CA) certificate file. If used, this must be the same on client and server.

### Timezone setting

`date_default_timezone_set("MyContinent/MyCity")`: Since version 5.1.0, PHP requires the timezone to be explicitly set. You can set it system-wide in `php.ini`, and if you did you can comment out this setting. But if you didn't (or you want ORSEE to use a different setting than the rest of the system), set it here. You find a list of all timezones that PHP recognizes here: http://php.net/manual/en/timezones.php

### Incoming Email module setting

If you wish to use the email module in ORSEE which retrieves emails from an external email account, then you have to set the access details here.

`$settings__email_server_type`: This can be either `pop3` or `imap`, depending on the email provider which you are using. Many allow both access options, then use `imap`.

`$settings__email_server_name`: The URL of the email server, usually something like `imap.myuniversity.edu` or `mail.otheruniversity.de`.

`$settings__email_server_port`: The port at which the pop3/imap server is listening. If not specified, then ORSEE will try the standard ports for pop3/imap.

`$settings__email_username`: The username to access the email account.
 
`$settings__email_password`: The password for the email account.

`$settings__email_ssl`: Set this to `true` if ORSEE should use an SSL-encrypted connection to the incoming mail server. Many modern providers require this. For example, Gmail-style configurations typically require SSL.

### Security settings

`session_set_cookie_params(...)`: This command configures the cookies used for ORSEE's PHP sessions. You should keep `httponly` enabled, so that the session cookie cannot be accessed via JavaScript. The `samesite` setting controls whether browsers send the session cookie when users arrive at ORSEE from another website. `Strict` offers strong protection, but may be inconvenient when users return from external authentication or other external workflows. On HTTPS servers, you should also enable the `secure` option so that the cookie is only sent over encrypted connections.

For a HTTP server, the distributed configuration uses:

<code>session_set_cookie_params(array('httponly'=>true,'samesite'=>'Strict'));</code>

For a HTTPS server, use:

<code>session_set_cookie_params(array('secure' => true,'httponly' => true,'samesite' => 'Strict'));</code>

### Stop site, tracking, debugging

`$settings__stop_admin_site`: Stating `y` here allows nobody to access the system's administration area via a web browser. This may be useful if you do manual database changes or upgrades and you want to prevent anybody from changing any data in the system.

`$settings__disable_orsee_tracking`: ORSEE includes a small tracking function which accesses www.orsee.org once per day (via the regular task functions) and tells orsee.org where the page is located and which version you are using. Other than that no information is transferred. This helps to keep track of active ORSEE installations. If you don't like this, you can set this to `y` and the tracking will be disabled.

The following two settings are for debugging purposes only. Unless you are programming, you won't need these functions. On a production system with public access, you should definitely disable them, as they might produce information which you do not want to be in public.

`$settings__time_debugging_enabled`: If set to `y`, this will track the time each page needs to load and display this information at the bottom of each page. 

`$settings__query_debugging_enabled`: If set to `y`, this will track all database queries that are executed by ORSEE when loading the current page/executing the current task. All these queries, including the time they needed, are displayed at the bottom of the page.

`ini_set("include_path", ...);`: This command is used to tell PHP where to find the ORSEE functions. In most cases, you won't need to change that. So unless you know what you are doing, leave it exactly as is.

### Outgoing mail transport

ORSEE can either use the traditional PHP/server mail setup, or send mail through PHPMailer using SMTP settings configured directly in `settings.php`.

`$settings__mail_transport`: This setting determines how ORSEE sends outgoing emails. Use `mail` for the traditional mail transport based on PHP's `mail()` function or a local sendmail wrapper. Use `phpmailer` to send email through PHPMailer and the SMTP settings below.

`$settings__sendmail_path`: If `$settings__mail_transport` is set to `mail`, ORSEE uses PHP's `mail()` function to send emails, which in turn relies on whatever is configured for PHP and the server. If this does not work properly, ORSEE can try to send emails directly via the local sendmail program (only on Linux servers). To do this, set "Type of sending emails" to `indirect` in Options/General settings. ORSEE will look for the local sendmail program in the path specified here. On Linux servers the program is usually located in `/usr/sbin/sendmail`.

The following settings are only used if `$settings__mail_transport` is set to `phpmailer`.

`$settings__phpmailer_host`: The hostname of the SMTP server through which ORSEE should send email.

`$settings__phpmailer_port`: The SMTP port. Common values are `587` for TLS and `465` for SSL.

`$settings__phpmailer_smtp_secure`: The type of SMTP encryption. Use `tls`, `ssl`, or an empty string if no encryption should be used.

`$settings__phpmailer_smtp_auth_type`: The SMTP authentication method. Use `none` for no authentication, `password` for username/password authentication, or `oauth2` for OAuth2 authentication.

`$settings__phpmailer_username`: The SMTP username. This is used when `$settings__phpmailer_smtp_auth_type` is set to `password`.

`$settings__phpmailer_password`: The SMTP password. This is used when `$settings__phpmailer_smtp_auth_type` is set to `password`.

`$settings__phpmailer_timeout`: The timeout in seconds for connections to the SMTP server.

`$settings__phpmailer_debug`: Set this to `y` to enable PHPMailer debug output. This is only useful for testing mail server settings and should not be enabled on a production system.

`$settings__phpmailer_smtp_oauth_identities`: If `$settings__phpmailer_smtp_auth_type` is set to `oauth2`, then PHPMailer will use OAuth2 authentication. This array allows you to define one or more sender identities. The keys are sender email addresses, or `*` as a fallback identity. For each identity, you can set the OAuth2 provider, identity, client ID, client secret, refresh token, token endpoint, scopes, and tenant information. Usually, you will only need one identity for the main sender email address used in ORSEE. For further details, see [[Outgoing email configuration |Installation%3A-Outgoing-email-configuration%3A-sendmail%2C-PHPmailer%2C-OAuth]]

All other configurations can be completed within the administration area of the system.

