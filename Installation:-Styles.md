
In ORSEE you can change the look and feel of the HTML output by employing `styles`. You can use different styles for the public and the administration area.

All styles are located in the `style/` directory in ORSEE's system root. Every subdirectory represents a style. The style used for the public area and the style used for the administration area can be selected in Options/[General settings](Online-configuration:-System-setup#general-settings).

To create a new style, copy one of the existing style folders and edit the new directory:

<code>
cd style
cp -r orsee mystyle
</code>

The new style will then appear in the style selection fields in Options/[General settings](Online-configuration:-System-setup#general-settings) and Options/[Colors](Online-configuration:-System-setup#colors).

Since ORSEE 3.4, styles are based on a CSS framework shared by all styles, plus a small set of style-specific files. A style folder can contain the following files:

  * `orsee.css`
  * `orsee_header.php`
  * `orsee_footer.php`
  * `colors.json`
  * images or other assets used by the style

The files `stylesheet.css`, `html_header.php`, and `html_footer.php` were used by older ORSEE versions and are no longer used by the new style system.

### CSS files and load order

ORSEE always loads the following CSS files:

  * `tagsets/css/bulma.min.css`
  * `tagsets/css/orsee_core.css`
  * `tagsets/css/orsee_default.css`

If the selected style folder contains an `orsee.css` file, ORSEE loads it after these core/default files:

<code>style/mystyle/orsee.css</code>

This means that `orsee.css` can override the default style definitions. It should contain only the style-specific rules: colors, typography, spacing differences, masthead/menu appearance, and other adjustments that make the style distinct. The structural layout rules should usually stay in `tagsets/css/orsee_core.css`.

If `orsee.css` does not exist, ORSEE still displays the page using the default CSS framework (orsee_default.css). This fallback is useful when upgrading an old style: you can first copy the old style folder, then gradually add an `orsee.css` file with only the custom rules you need.

### HTML header and footer templates

When generating a HTML page, ORSEE first prints out the `<HTML>` tag, the `<HEAD>` section, the CSS/JavaScript includes, and the starting `<BODY>` structure. It then loads the style header template, prints the ORSEE page content, loads the style footer template, and finally closes the page.

The style-specific header and footer templates are:
  * `orsee_header.php`
  * `orsee_footer.php`

If these files do not exist in the selected style folder, ORSEE uses the default templates:
  * `tagsets/css/orsee_default_header.php`
  * `tagsets/css/orsee_default_footer.php`

The header and footer templates should not contain the whole page structure. They are inserted into ORSEE's generated layout. Usually, they are used for the masthead, logos, background elements, footer text, and other style-specific framing elements.

The ORSEE menu itself is no longer hard-coded into the style header. The menu structure is configured in `Options/Admin menu and pages` and `Options/Public menu and pages`. The menu mode is selected in Options/[General settings](Online-configuration%3A-System-setup#general-settings). The available menu modes include vertical and horizontal variants.

This is different from older ORSEE styles, where the header contained placeholders such as `#navigation#` or `#navigation_horizontal#`. These placeholders are legacy and should not be used in new styles.

### Colors

Most colors used in ORSEE can be configured in Options/[Colors](Online-configuration%3A-System-setup#colors).

ORSEE determines colors in the following order:
  * First, ORSEE starts with the built-in default color values defined by the system.
  * Then, if the selected style folder contains a readable `colors.json` file, ORSEE uses the values from that file as the style's color defaults.
  * Finally, color values stored in the database through Options/[Colors](Online-configuration%3A-System-setup#colors) override the previous values.

This means that `colors.json` defines the color scheme shipped with a style, while Options/[Colors](Online-configuration%3A-System-setup#colors) defines the color scheme currently configured for a particular ORSEE installation.

To take over colors from your style's `colors.json`, go to Options/[Colors](Online-configuration%3A-System-setup#colors), select the style, empty the color text fields, and click `Change`. The colors will then be refilled from the style's `colors.json` file. Otherwise, the database values remain active.

The Options/[Colors](Online-configuration%3A-System-setup#colors) page also allows you to export the current color scheme as a `colors.json` file. You can place this file into a style folder to make these colors the default colors for that style.

Dark mode colors are automatically derived from light mode colors.

### Images and other assets

A style folder may contain images or other files used by the style, such as a laboratory logo, university logo, or decorative background image.

For example, the styles shipped with ORSEE include ORSEE logo files. You can replace these with your own images or add additional images and reference them from `orsee_header.php`, `orsee_footer.php`, or `orsee.css`.

When referencing images from CSS, use paths relative to the CSS file. For example, if `logo.png` is located in the same style folder as `orsee.css`, it can be referenced from `orsee.css` as:

<code>background-image: url("logo.png");</code>

### Creating a new style

A practical way to create a new style is:
  * Copy an existing style folder, for example `style/orsee`.
  * Rename the copied folder.
  * Select the new style in Options/[General settings](Online-configuration%3A-System-setup#general-settings).
  * Adjust `orsee.css`.
  * Adjust `orsee_header.php` and `orsee_footer.php` if you want a different masthead/footer.
  * Adjust colors in Options/[Colors](Online-configuration%3A-System-setup#colors).
  * Export the color scheme as `colors.json` if you want to ship or preserve it with the style.
  * Test the style in both the public and administration area.
  * Test desktop, tablet, and mobile views.

When creating a new style, avoid copying large parts of `tagsets/css/orsee_core.css` into your style. If you only want to change colors, fonts, borders, shadows, spacing, or logo/header appearance, this should usually be done in `orsee.css` and `colors.json`.

If you find that you need to change the structural behavior of a general ORSEE component, it may be better to change or improve the shared CSS framework instead of adding many style-specific overrides.

### Upgrading an old style

Styles from older ORSEE versions usually contain files such as:
  * `stylesheet.css`
  * `html_header.php`
  * `html_footer.php`

These files are no longer loaded by ORSEE's new style system. To upgrade such a style:
  * Create a new style folder under `style/`.
  * Create or copy an `orsee.css` file.
  * Move relevant CSS rules from the old `stylesheet.css` into `orsee.css`, but only keep rules that are still needed.
  * Rename/adapt the old `html_header.php` to `orsee_header.php`.
  * Rename/adapt the old `html_footer.php` to `orsee_footer.php`.
  * Remove old menu placeholders such as `#navigation#` and `#navigation_horizontal#`.
  * Configure the public and admin menus in Options/Public menu and pages and Options/Admin menu and pages.
  * Configure the menu mode in Options/[General settings](Online-configuration%3A-System-setup#general-settings).
  * Configure colors in Options/[Colors](Online-configuration%3A-System-setup#colors).
  * Export the resulting color scheme as `colors.json` and place it in the style folder if you want the style to carry its own color defaults.
  * Test both LTR and RTL languages if your system uses right-to-left languages.
  * Test desktop, tablet, and mobile views.

When upgrading an old style, you do not need to recreate every detail immediately. If `orsee.css`, `orsee_header.php`, or `orsee_footer.php` are missing, ORSEE falls back to the default CSS/header/footer behavior. This makes it possible to migrate a style step by step.

### Other files that affect the layout in ORSEE

For icons, ORSEE uses Font Awesome. The respective files are included in:
<code>tagsets/fonts/fontawesome/</code>
You can freely choose menu icons yourself, see `Options/Admin menu and pages` and `Options/Public menu and pages`.

ORSEE also includes CSS and JavaScript for form controls and interface components, such as date pickers, color pickers, icon selectors, query tools, list tools, and switch controls. These files are located in:

<code>tagsets/js/</code>
and
<code>tagsets/css/</code>

You should normally not edit external/minified library files directly. Style-specific changes should usually go into `style/yourstyle/orsee.css`, and general ORSEE framework changes should go into the shared ORSEE CSS files.
