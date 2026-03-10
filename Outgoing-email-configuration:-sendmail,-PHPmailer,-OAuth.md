


Per default, ORSEE uses PHP's mail() function to send emails, which in turn relies on
whatever is configured for PHP / the server. If this does not work properly
(e.g., the "envelope sender address" is not set correctly and mail delivery is refused
by the configured mail server, ORSEE can try to send emails directly via the local 
sendmail program (only on Linux servers). To do this, set "Type of sending emails" to
"indirect" in Options/General settings. ORSEE will look for the local sendmail program
in the following path.

### Basics

ORSEE supports two outgoing mail transports:
- the legacy PHP `mail()` / sendmail wrapper
- PHPMailer via SMTP

PHPMailer can work without authentication, use username/password authentication, or authenticate via OAuth2/XOAUTH2.

All email settings are done in

<code>/config/settings.php</code>

### Outgoing mail transport

Use `%%$settings__mail_transport%%` to choose the transport.

```php
$settings__mail_transport="mail";
```

Set this to `mail` if you want ORSEE to use PHP's `mail()` function. Set it to `phpmailer` if you want ORSEE to connect directly to an SMTP server.

## Legacy mail() / sendmail path

If `%%$settings__mail_transport%%` is `mail`, ORSEE uses PHP's mail stack. If your environment requires the local sendmail binary, set:

```php
$settings__sendmail_path="/usr/sbin/sendmail";
```

This path is relevant for Linux server setups where mail is sent indirectly through local sendmail.

## PHPMailer SMTP settings

If `%%$settings__mail_transport%%` is `phpmailer`, configure SMTP with these settings:

```php
$settings__phpmailer_host="your.smtp.mailserver.com";
$settings__phpmailer_port=587;
$settings__phpmailer_smtp_secure="tls";
$settings__phpmailer_smtp_auth_type="password";
$settings__phpmailer_username="";
$settings__phpmailer_password="";
$settings__phpmailer_timeout=15;
$settings__phpmailer_debug="n";
```

`%%$settings__phpmailer_smtp_auth_type%%` supports:
- `none`: no SMTP authentication
- `password`: SMTP username/password
- `oauth2`: OAuth2/XOAUTH2



## OAuth identity definitions
The OAuth walkthrough below is currently documented for Google because that flow has been tested end-to-end.


If `%%$settings__phpmailer_smtp_auth_type%%` is `oauth2`, ORSEE uses `%%$settings__phpmailer_smtp_oauth_identities%%`.

This array supports multiple identities (for example different sender addresses and/or different providers). In most installations, one identity is sufficient.

```php
$settings__phpmailer_smtp_oauth_identities=array(
    "*"=>array(
        "provider"=>"google",
        "identity"=>"",
        "client_id"=>"",
        "client_secret"=>"",
        "refresh_token"=>"",
        "token_endpoint"=>"",
        "scopes"=>"",
        "tenant"=>"common"
    )
);
```

Field meaning:
- `provider`: currently typically `google` (or later `microsoft` / custom provider usage)
- `identity`: sender mailbox identity (for example `yourlab@gmail.com`)
- `client_id`: OAuth client ID from provider
- `client_secret`: OAuth client secret from provider
- `refresh_token`: optional prefilled refresh token; can also be obtained through ORSEE UI
- `token_endpoint`: optional override; if empty, ORSEE uses provider default
- `scopes`: optional override; if empty, ORSEE uses provider defaults
- `tenant`: used for Microsoft endpoint construction (`common` as default)

---

# Google OAuth Setup (tested)

## 1) Google Cloud setup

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

## 2) Enter values in ORSEE config (`config/settings.php`)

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

Leave `refresh_token` empty if you want ORSEE to obtain and store it via the UI flow.

## 3) Use ORSEE UI to authenticate and obtain refresh token

1. Open `Admin -> Options -> System setup -> Configure OAuth Tokens`.
2. Select your configured identity.
3. Click **Authenticate with provider**.
4. You are redirected to Google. Log in and confirm consent.
5. You are redirected back to ORSEE. Depending on your session/cookie security settings (in `php.ini` or in `config/settings.php`), you may be asked to log in again.
6. ORSEE automatically exchanges the returned authorization code for tokens and stores the OAuth refresh token in the database.
7. Whenever ORSEE sends email, it uses the refresh token to request a short-lived access token and authenticates SMTP with OAuth2.
8. Use **Test current OAuth refresh token** to verify that the stored refresh token is still valid.
9. If the test fails, re-run **Authenticate with provider** to obtain a new refresh token.

## Notes and troubleshooting

- If Google returns `redirect_uri_mismatch`, verify that the redirect URI in Google Cloud exactly matches the ORSEE URL (protocol, host, path, and port).
- OAuth tokens are stored in ORSEE table `or_oauth_tokens`.
- Refresh tokens can stop working (for example after account-security changes or because the OAuth app remains in testing mode). In that case, re-authentication is required.
