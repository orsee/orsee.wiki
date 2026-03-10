
### Basics

ORSEE supports two outgoing mail transports:
- the legacy PHP `mail()` / sendmail wrapper
- PHPMailer via SMTP

PHPMailer can work without authentication, use username/password authentication, or authenticate via OAuth2/XOAUTH2.

All email settings are done in

<code>/config/settings.php</code>

The main switch is `$settings__mail_transport`. If set to `mail`, ORSEE will simply use PHP's mail() function. If set to `phpmailer`, ORSEE will engage PHPmailer for sending emails. 


### Legacy mail() / local sendmail

When `$settings__mail_transport="mail"`, then ORSEE will use whatever is configured for PHP, which in turn a Linux system uses the local `sendmai`l program/wrapper, which in turn typically uses whatever is configured for the server. On Windows, email transport can be configured in `php.ini`.

If the sending of emails via PHP's `mail()` function does not work properly (e.g., the "envelope sender address" is not set correctly and mail delivery is refused
by the configured mail server), then ORSEE can try to send emails directly via the local 
`sendmail` program (only on Linux servers). To do this, set `Type of sending emails` to
`indirect` in Options/General settings. ORSEE will look for the local sendmail program
in the path that is set in

<code>$settings__sendmail_path="/usr/sbin/sendmail";</code>


### PHPMailer SMTP settings

If `$settings__mail_transport` is `phpmailer`, then you need to configure the SMTP server with these basic settings:

```
$settings__phpmailer_host="your.smtp.mailserver.com";
$settings__phpmailer_port=587;
$settings__phpmailer_smtp_secure="tls"; // "" or "tls" or "ssl" 
```
With `$settings__phpmailer_smtp_auth_type` you can determine how PHPmailer authenticates with the SMTP server. It can be either `none` (no authentication at all) or `password` (SMTP username/password authentication) or `oauth2` (OAuth2/XOAUTH2 authentication).

The setting `$settings__phpmailer_timeout` determines how long (in seconds) PHPmailer() waits for a SMTP server response before giving up - best leave it at the default unless you know what you are doing.

If `$settings__phpmailer_debug` is set to `y` then the communication of PHPMailer with teh SMTP server for each single outgoing email will be logged to PHP's log file. This is great for trouble-shooting, but in a production environment this should alway be set to `n`.

### PHPMailer SMTP Username and Password authentication

If you have chosen `$settings__phpmailer_smtp_auth_type="password"`, then you simply set the username and password in 

```
$settings__phpmailer_username="";
$settings__phpmailer_password="";
```

and all should be working well.


### PHPMailer SMTP OAuth2/XOAUTH2 authentication

The basic idea behind OAuth2 authetication is that 
- you create a client ID and a client secret at a mail provider (Google, Microsoft, ...),
- you connect with these from your app (your ORSEE installation) and authenticate for an email address at the provider that then can be used to send emails from ORSEE,
- in exchange for this authentication your ORSEE receives a long-lasting "refresh token",
- using this "refresh token" your ORSEE can obtain an "access token" whenever it needs to send emails (which are short-lived),
- and using the access token ORSEE can authenticate with the provider's SMTP server to send emails from that provider email address.


If `$settings__phpmailer_smtp_auth_type` is `oauth2`, ORSEE uses the array `$settings__phpmailer_smtp_oauth_identities` for OAuth configuration. This array supports multiple identities (for example different sender addresses and/or different providers), but in most use cases, one identity should be sufficient.

The different fields in each array item mean the following:
- key '*': leave as is, or replace with a keyname for this identity, e.g. "orsee_email"
- `provider`: `google` or `microsoft` or `custom`
- `identity`: sender mailbox identity (for example `yourlab@gmail.com`)
- `client_id`: OAuth client ID from provider
- `client_secret`: OAuth client secret from provider
- `refresh_token`: optional prefilled refresh token; but better obtain through ORSEE UI (see below)
- `token_endpoint`: optional override; for Google and Microsoft ORSEE uses provider default if empty 
- `scopes`: optional override; for Google and Microsoft ORSEE uses provider default if empty
- `tenant`: used for Microsoft endpoint construction (`common` as default)

You can use the ORSEE configuration page `Options/Configure OAuth Tokens` to authenticate your ORSEE app/OAuth client and obtain a refresh token.

### Google OAuth Setup walkthrough (tested)

The OAuth walkthrough below is currently documented for Google because that flow has been tested end-to-end. If anyone can document the setup with Microsoft, please be in touch.


#### 1) Google Cloud setup

1. Open Google Cloud Console and select or create a project.
2. Go to `Menu -> Google Auth platform -> Branding`.
3. Enter:
   - App name: `ORSEE <your uni>`
   - User support email: your lab email address (for example `lab@your-uni.edu`)
   - Application home page: your ORSEE address (for example `https://orsee.your-uni.edu/`)
   - Application privacy policy link: your ORSEE privacy page, if available (for example `https://orsee.your-uni.edu/public/privacy.php`)
   - Application terms of service link: your ORSEE rules page, if available (for example `https://orsee.your-uni.edu/public/rules.php`)
   - Authorized domains: your university domain (for example `your-uni.edu`)
   - Developer contact information: your contact email (for example `lab@your-uni.edu`)
4. Go to `Clients` and create a client:
   - Application type: `Web application`
   - App name: `ORSEE <your uni>`
   - Authorized redirect URI: full URL to ORSEE OAuth token page, for example:
     `https://orsee.your-uni.edu/admin/options_oauth_tokens.php`
5. Save the generated **Client ID** and **Client secret**.


#### 2) Enter values in ORSEE config (`config/settings.php`)

After Google Cloud setup (when Client ID and Client secret are known), configure ORSEE.

1. Enable PHPMailer + SMTP + OAuth2:

```php
$settings__mail_transport="phpmailer";
$settings__phpmailer_host="smtp.gmail.com";
$settings__phpmailer_port=587;
$settings__phpmailer_smtp_secure="tls";
$settings__phpmailer_smtp_auth_type="oauth2";
```

2. Add one OAuth identity entry:

```php
$settings__phpmailer_smtp_oauth_identities=array(
    "*"=>array(
        "provider"=>"google",
        "identity"=>"yourgmail@gmail.com",
        "client_id"=>"PASTE_CLIENT_ID",
        "client_secret"=>"PASTE_CLIENT_SECRET",
        "refresh_token"=>"",
        "token_endpoint"=>"",
        "scopes"=>"https://mail.google.com/",
        "tenant"=>"common"
    )
);
```

Leave `refresh_token` empty. We will obtain it using the ORSEE OAuth authentication page in Options.

#### 3) Use ORSEE UI to authenticate and obtain refresh token

1. Go to `Options/Configure OAuth Tokens`.
2. Select your configured identity.
3. Click `Authenticate with provider`.
4. You are redirected to Google. Log in and confirm consent.
5. You are redirected back to ORSEE. Depending on your session/cookie security settings (in `php.ini` or in `config/settings.php`), you may be asked to log into ORSEE again.
6. ORSEE automatically exchanges the returned authorization code for an OAuth refresh token and stores it in the database.
7. Whenever ORSEE sends email, it uses the refresh token to request short-lived access tokens, which are used to authenticate SMTP with OAuth2 when sending emails.
8. Use `Test current OAuth refresh token` to verify that the stored refresh token is still valid.
9. If the test fails, re-run `Authenticate with provider` to obtain a new refresh token.

#### Notes and troubleshooting

- If Google returns `redirect_uri_mismatch`, verify that the redirect URI in Google Cloud exactly matches the ORSEE URL `https://orsee.your-uni.edu/admin/options_oauth_tokens.php` (protocol, host, path, and port).
- Refresh tokens can stop working (for example after account-security changes or because the OAuth app remains in testing mode). In that case, re-authentication is required.


### Microsoft 365 OAuth Setup walkthrough (theoretical / not yet tested)

The walkthrough below is based on Microsoft documentation and ORSEE's current OAuth implementation, but it is not yet tested end-to-end in production. Please treat it as a careful starting point and verify in your own tenant.


#### 1) Microsoft Entra setup

1. Open the Microsoft Entra admin center and select your tenant.
2. Go to `Applications -> App registrations` and create a new app registration.
3. Enter:
   - Name: `ORSEE <your uni>`
   - Supported account types: usually `Accounts in this organizational directory only` (single-tenant) for university setups
   - Redirect URI platform: `Web`
   - Redirect URI: full URL to ORSEE OAuth token page, for example:
     `https://orsee.your-uni.edu/admin/options_oauth_tokens.php`
4. After creating the app, copy the `Application (client) ID`.
5. Go to `Certificates & secrets` and create a `Client secret`. Copy the secret value.
6. Go to `API permissions` and add delegated permissions for SMTP OAuth.
   - Typical required scope for SMTP is `SMTP.Send` on resource `https://outlook.office.com/`
   - Also include `offline_access` so ORSEE can receive a refresh token
7. In many university tenants, admin consent is required. If needed, grant admin consent for your organization.
8. Ensure SMTP AUTH is allowed for the mailbox you want to use. If SMTP AUTH is disabled at tenant or mailbox level, OAuth login can still fail even with correct tokens.


#### 2) Enter values in ORSEE config (`config/settings.php`)

After Microsoft app registration (when Client ID and Client secret are known), configure ORSEE.

1. Enable PHPMailer + SMTP + OAuth2:

```php
$settings__mail_transport="phpmailer";
$settings__phpmailer_host="smtp.office365.com";
$settings__phpmailer_port=587;
$settings__phpmailer_smtp_secure="tls";
$settings__phpmailer_smtp_auth_type="oauth2";
```

2. Add one OAuth identity entry:

```php
$settings__phpmailer_smtp_oauth_identities=array(
    "*"=>array(
        "provider"=>"microsoft",
        "identity"=>"yourmailbox@your-uni.edu",
        "client_id"=>"PASTE_CLIENT_ID",
        "client_secret"=>"PASTE_CLIENT_SECRET",
        "refresh_token"=>"",
        "token_endpoint"=>"",
        "scopes"=>"https://outlook.office.com/SMTP.Send offline_access",
        "tenant"=>"common"
    )
);
```

For single-tenant setups, you may prefer your real tenant ID instead of `common`.

Leave `refresh_token` empty. We will obtain it using the ORSEE OAuth authentication page in Options.


#### 3) Use ORSEE UI to authenticate and obtain refresh token

1. Go to `Options/Configure OAuth Tokens`.
2. Select your configured identity.
3. Click `Authenticate with provider`.
4. You are redirected to Microsoft login. Log in with the mailbox account and confirm consent.
5. You are redirected back to ORSEE. Depending on your session/cookie security settings (in `php.ini` or in `config/settings.php`), you may be asked to log into ORSEE again.
6. ORSEE automatically exchanges the returned authorization code for an OAuth refresh token and stores it in the database.
7. Whenever ORSEE sends email, it uses the refresh token to request short-lived access tokens, which are used to authenticate SMTP with OAuth2 when sending emails.
8. Use `Test current OAuth refresh token` to verify that the stored refresh token is still valid.
9. If the test fails, re-run `Authenticate with provider` to obtain a new refresh token.

#### Notes and troubleshooting

- If Microsoft returns a redirect URI mismatch error, verify that the redirect URI in Entra exactly matches the ORSEE URL `https://orsee.your-uni.edu/admin/options_oauth_tokens.php` (protocol, host, path, and port).
- If ORSEE can obtain tokens but SMTP authentication fails, first check whether SMTP AUTH is enabled for that mailbox and allowed by tenant policy.
- Tenant security controls (conditional access, MFA requirements, restricted consent) can block delegated OAuth flows. If so, involve your M365 administrator.
