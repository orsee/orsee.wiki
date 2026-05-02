
### Participant profile fields and layout

#### Introduction

The participant profile configuration determines which data fields exist for participants, how these fields behave, and how the participant profile form is displayed in the public and administration areas.

The ORSEE profile system has three layers:
  * MySQL columns in the `or_participants` table. These store the actual participant data.
  * Profile field definitions. These define the type, labels, validation rules, default values, search behavior, and other properties of each field.
  * Structured profile layouts. These define where fields, section headings, and explanatory text blocks are displayed in the public and admin profile forms.

You should read this section carefully before making structural changes to the participant profile. Creating or deleting MySQL columns changes the participant database table itself. These operations can take some time on large databases and should be planned carefully. It is recommended to stop the public site in Options/[General settings](Online-configuration%3A-System-setup#general-settings) while changing profile fields and layouts.

The profile system uses a draft/current workflow. Most changes to field definitions and layouts are first saved as a draft and only become active when you activate the new layout. This allows you to configure and preview changes before they affect the live participant forms.

There are three important exceptions:
  * Creating a new MySQL column is immediate (but the field is not show in the participant form until it is fully configured and the draft is activated).
  * Deleting a profile field drops the MySQL column immediately. This field will not be shown in the participant form anymore.
  * The setting `Participant profile rendering mode` determines whether ORSEE uses the new structured layout or the legacy HTML template.

Older installations can continue to use the legacy profile template for backward compatibility, but should move to the structured layout when possible. In particular the display of the participant form in mobile view will not be optimal.

#### Basic workflow

To add a new participant profile field, the usual workflow is:
  - Create a new MySQL column in the participant table.
  - Configure the profile field definition (including its scope, which will add the field to the structured profile layout).
  - Preview the draft layout.
  - Activate the draft.

After activation, the new field and layout become visible according to their scopes and subpool restrictions.

#### Creating a new MySQL column
The page Options/Participant profile fields contains a button `Create new MySQL table column`. This creates a new column in the ORSEE participant table and creates an index for that column.

The column name must start and end with a lowercase letter and may contain only lowercase letters and underscores. Choose the name carefully. It is used internally by ORSEE and should not be changed later.

The available column types are:
  * `varchar(250)`: This is the most versatile type and is recommended for most fields. It can store short text, numbers, IDs, and values selected from lists. It must be used for `select_lang`, `radioline_lang`, and `checkboxlist_lang` fields.
  * `mediumtext`: Use this for longer free text, for example larger note fields.
  * `integer`: Use this only for fields that should store integer numbers and nothing else. In many cases, `varchar(250)` is still preferable because it is more flexible.

When creating a new column, ORSEE also checks whether the chosen column name conflicts with an existing `content_type` in the `or_lang` table. This matters because fields of type `select_lang`, `radioline_lang`, and `checkboxlist_lang` use their MySQL column name as language-item category.

Creating a column and index can take some time on large participant databases. Be patient and avoid running this operation while participants are using the system.

#### Configuring a participant profile field

After a column exists, click `Configure` or `Edit` on Options/Participant profile fields.

The configuration form is divided into sections:
  * Basics
  * Form field settings
  * Layout properties
  * Field properties
  * Search properties
  * Checks
  * Uniqueness

Most fields include (English-only) tooltips in the ORSEE interface. Move the mouse over a setting to see a short explanation.

##### Basics
The basic settings determine whether a field is used at all and where it applies.
* `Enabled?`: Determines whether ORSEE uses the field. Disabled fields remain in the database, but are not shown in the active forms.
* `Field name`: The internal display name of the field in all installed languages. This is used in the configuration interface and in result tables.
* `Scopes`: The form contexts in which the field applies. The available scopes are:
  * `Public create form`: The public registration form for new participants.
  * `Public edit form`: The public profile edit form for existing participants.
  * `Public profile form in admin area`: The public/profile part when an admin creates or edits a participant.
  * `Admin-only form part`: The admin-only part of the participant edit form.
The `Admin-only form part` is displayed separately in the admin participant edit form. A field should usually either belong to the public/profile part or the admin-only part, not both.
* `Restrict to subpools`: Limits the field to selected sub-subjectpools. If no subpool is selected, the field applies to all subpools.

##### System fields

ORSEE treats a few profile fields as system fields:
  * `email`
  * `language`
  * `subscriptions`

These fields are always available and cannot be deleted. Their type and core behavior are fixed, but some layout texts and display properties can still be edited.

#### Field types

The most important field types are:

* `select_lang`: A select dropdown whose options are configured as localized language items.
* `radioline_lang`: A radio-button list whose options are configured as localized language items.
* `checkboxlist_lang`: A checkbox list whose options are configured as localized language items. Multiple values can be selected.
* `select_numbers`: A select dropdown with numeric values.
* `textline`: A single-line text input.
* `email`: An email input. Values are validated as email addresses. This field type can also be used for secondary email fields.
* `phone`: A phone-number input with country picker.
* `textarea`: A larger free-text input.
* `date`: A date field with date picker.
* `boolean`: A yes/no field.

`select_list` and `radioline` are legacy field types. They are kept for backward compatibility with old ORSEE installations. Do not use them for new fields; use `select_lang` or `radioline_lang` instead. You can convert them at any time to select_lang and radioline_lang, respectively.


#### Type-specific settings

After selecting a field type, ORSEE shows the settings that apply to that type. Some settings are shared by several types, while others are only meaningful for one specific type.

* For `select_lang`, `radioline_lang`, and `checkboxlist_lang`, the available options are configured in Options/Items for profile fields. The field definition controls whether a `None` option is shown and whether values are ordered alphabetically or by the fixed order configured on the items page.

* For `select_numbers`, the field definition controls:
  * `Include a "none" option`
  * `Start number`
  * `End number`
  * `Step size`
  * `Reverse values`

* The numeric settings for `select_numbers` can use `func:` expressions. What follows `func:` is interpreted as a PHP expression and evaluated at runtime. For example, for a year-of-birth field you can use `func:(int) date("Y")-100` as start value and `func:(int) date("Y")-17` as end value.

* For `textline`, the field definition controls the visible field size, the maximal input length, and whether input should be forced to left-to-right direction. The latter can be useful for fields that store codes, IDs, or other left-to-right values even in right-to-left languages.

* For `email`, the field definition controls the visible field size, maximal input length, and email entry mode. In email entry mode, ORSEE can either ask for the full email address or only for the local username part and add a fixed domain automatically. Email fields are always validated as email addresses.

* For `phone`, the field definition controls the default country code, preferred countries shown at the top of the country picker, and whether the field is displayed/input as national or international number.

* For `textarea`, the field definition controls the number of columns, number of rows, and wrapping mode.

* For `date`, the field definition controls:
  * `Date default`: none, fixed date, or current date.
  * `Date format`: full date, month and year, or year only.
  * `Fixed default date`: the fixed default date if the mode is set to fixed date.

* For `boolean`, the field definition controls whether the field is displayed as a checkbox or as a yes/no switch.

* For legacy `select_list` and `radioline` fields, the old option values and language symbols are stored directly in the field definition. These settings are kept only for backward compatibility. For new fields, use `select_lang`, `radioline_lang`, or `checkboxlist_lang`.


#### Localized labels and texts

Several field properties are localized directly in the field definition:
  * Field name
  * Field label
  * Text before
  * Text after
  * Help text
  * Error text for empty compulsory fields
  * Error text for regular-expression mismatch
  * Error texts for uniqueness checks

These fields are edited once per installed language. ORSEE then displays them in the participant form according to the language of the current user or participant.

* `Field label` is shown above the input field. If no field label is set, ORSEE falls back to the field name.
* `Text before` and `Text after` are shown directly before and after the form control. These are useful for sentence-like forms, for example "I started my studies in [field]" or when you ask for "X per cent".
* `Help text` is shown in small font below the field label.

#### Default values

The `Default value` setting defines which value is prefilled when a new participant profile is created.

The input control for the default value depends on the field type:
  * For `boolean`, ORSEE shows a select field with `None`, `Yes`, and `No`.
  * For `select_lang` and `radioline_lang`, ORSEE shows a select field with the configured options.
  * For `checkboxlist_lang`, ORSEE shows a checkbox list with the configured options.
  * For `textarea`, ORSEE shows a textarea.
  * For `date`, ORSEE uses separate date-default settings.
  * For other field types, ORSEE shows a text input.

If a `select_lang`, `radioline_lang`, or `checkboxlist_lang` field has no options yet, ORSEE cannot show a default-value list. In that case, create the options first in Options/Items for profile fields.


#### Statistics

The setting `Include in statistics` determines whether ORSEE includes the field in participant statistics, and if so whether it should be shown as pie chart or bar chart where applicable.

#### Search and list behavior

The search properties determine whether a field is included in participant searches and result lists.
* `Include in participant search`: Makes the field available in the participant search query builder.
* `Include in experiment assignment search`: Makes the field available when assigning participants to experiments.
* `Search result sort order`: Optional SQL sort order used when displaying result lists involving this field.
* `Link as email in result lists`: Treats the value as an email address when shown in result lists.
* `Use as secondary email`: Marks the field as a secondary email target. This is useful if participants may have an additional email address, but does note make that address the primary login address. ORSEE will send invitation, reminder, bulk, enrollment confirmation, enrollment cancellation and no-show warning emails to that email address too, but the participant will still need to use their primary email address for login and to receive password reset emails.

#### Validation checks

* `Compulsory?`: If set to yes, the field must be filled in when the field is shown in the respective form context.
* `Field is empty - Error text`: Localized error message shown when a compulsory field is empty.
* `PERL Regular Expression`: Optional regular expression applied to submitted values. The expression must be written as a PHP/PCRE regular expression, including starting and trailing slashes. For example:
```text
/^[0-9]{4}$/
```
For a complete documentation of Perl Compatible Regular Expressions (PCRE) as used in PHP, see [http://php.net/manual/en/pcre.pattern.php](http://php.net/manual/en/pcre.pattern.php). Note that fields of type `email` are automatically checked for email address validity.

* `No pattern match - Error text`: Localized error message shown if the regular expression does not match.


#### Uniqueness checks

ORSEE can require that a field value is unique.
* `Field must be unique on profile creation page`: Checks uniqueness when a participant creates a new profile.
* `Not unique on profile creation - Error text`: Localized error message shown if the value already exists.
* `If not unique, tell if profile is unsubscribed`: Shows special information if the matching profile exists but is unsubscribed.
* `If not unique, email profile access link`: For token-based authentication, ORSEE can email the existing profile access link again when a uniqueness conflict occurs.
* `Field must be unique on profile change`: Checks uniqueness when participants edit their profile.
* `Not unique on profile change - Error text`: Localized error message shown if the value already exists during profile editing.

#### Structured participant profile layout

The structured profile layout is edited on Options/Participant profile fields.

The page contains two layout lists:
  * Fields public form
  * Fields admin-only form

The public form list controls the fields and blocks for which a `scope` is set for public registration, public profile editing, or the public/profile part of the admin participant edit form. The admin-only form list controls the fields for which the `scope` is set to the  admin-only part of the participant edit form.

The layout consists of blocks. The available block types are:
  * Field block: Displays a participant profile field.
  * Section block: Starts a new visual section with a localized section title.
  * Text block: Displays localized explanatory text.
  
You can move blocks by drag and drop. You can add text and section blocks from the `Add` dropdown. Field blocks are available when the respective field is enabled and applicable to the public or admin layout. Click `Save` below a layout list to save the new draft order.

The page also shows fields that are disabled, not configured, or not placed in any active layout. These fields are shown in the section `Disabled, unplaced, and new fields`.

#### Sections and text blocks

Section blocks start a new visual surface/card in the participant form. They are useful for grouping fields, for example "Contact data", "Study information", or "Internal notes".

Text blocks add explanatory text to the form. They can be used for short instructions or additional information.

Both section and text blocks can be edited in all installed languages. They can also be restricted by scope and subpool, just like fields. This makes it possible to show different instructions for different subpools or only in selected form contexts.

The `Short name` of a block is only used in the layout editor to make blocks easier to recognize. It is not displayed to participants.

#### Scopes and subpools

Scopes determine where a field or block may appear. Subpool restrictions determine for which sub-subjectpools it applies.

For example, a field can be configured to appear:
  * only on the public registration form,
  * on both public registration and public profile editing,
  * only in the admin-only form part,
  * only for selected subpools,
  * or for all public/admin contexts and all subpools.

If a field or block has no subpool restriction, it applies to all subpools.

If a field is compulsory but is not shown in a given context/subpool combination, it cannot be filled in there. Therefore, when making fields compulsory, make sure that the field is actually included in the corresponding layout and applicable to the corresponding scopes and subpools.

#### Variants

Variants allow a field to behave differently in different contexts or subpools. The baseline field definition is the default behavior. A variant overrides selected baseline properties for selected scope/subpool combinations.

For example, a field can have:
  * one label on the public registration form and another label in the admin area,
  * a different help text for a specific subpool,
  * a different compulsory setting for a specific form context,
  * a different default value for a specific subpool,
  * or a different rendering type where this is appropriate.

To add a variant, open the field configuration page and click `Add variant`.

When editing a variant, first select:
  * the scope contexts for which the variant applies,
  * the subpools for which the variant applies.

Then check `Override` next to each property that should differ from the baseline. Only checked properties are overridden. All other properties continue to use the baseline definition.

ORSEE prevents overlapping variants for the same field. This means that two variants for the same field cannot apply to the same scope/subpool combination, because ORSEE would otherwise not know which variant should win.

Variant choices are limited by the baseline field definition. For example, if the baseline field is restricted to certain subpools, variants can only be created within those subpools.

#### Draft, preview, and activation
Profile field definitions and structured layouts use a draft/current workflow. When you edit a field definition, add a variant, move fields in the layout, or edit text/section blocks, the changes are saved as draft. They do not become active immediately.

The profile field page marks changed fields and blocks visually. To review and activate changes, click `Preview and activation`. The activation page lets you choose a preview scope and subpool. It shows a side-by-side comparison of:
  * the current public profile layout,
  * the new public profile layout,
  * the current admin-only layout,
  * the new admin-only layout.

After checking the preview, click `Activate new layout`. ORSEE then copies all draft field definitions and draft layouts to the current/active version.

Profile field deletions are not part of this draft workflow. Deleting a field drops the database column immediately.

#### Activating the structured layout
The structured layout is only used if Options/[General settings](Online-configuration%3A-System-setup#general-settings) has
```text
Participant profile rendering mode = structured_layout
```

If this setting is still set to `legacy_template`, ORSEE continues to use the old HTML template even if you configured the new structured layout. For upgrades from older ORSEE versions, this allows you to prepare the structured layout while the old template remains active. After reviewing and activating the structured layout, change the rendering mode to `structured_layout`.


#### Legacy select_list and radioline fields

Older ORSEE installations may contain fields of type `select_list` or `radioline`. These types define their possible values directly in the field definition by listing option values and language symbols. These types are kept for backward compatibility. They should not be used for new fields. If a field currently has type `select_list` or `radioline`, ORSEE restricts the type selector to that current type and shows a conversion button:
  * `select_list` can be converted to `select_lang`.
  * `radioline` can be converted to `radioline_lang`.

During conversion, ORSEE keeps the existing stored participant values valid. The old option values become the `content_name` values in the `or_lang` table, and the old language symbols are copied into the new localized option items. ORSEE refuses the conversion if existing language rows for that field would conflict with the generated option items. After conversion, the option labels can be edited in Options/Items for profile fields.

#### Deleting a participant profile field
The `Delete` button on the profile field configuration page deletes the profile field configuration and drops the MySQL column and its index from the participant table. This permanently deletes all data stored in that field. There is no recovery unless you restore a database backup. If you are unsure whether you may need the data later, disable the field instead of deleting it. A disabled field is no longer shown in forms, but the database column and its data remain available. System fields such as `email`, `language`, and `subscriptions` cannot be deleted.

### Items for profile fields

Fields of type `select_lang`, `radioline_lang`, and `checkboxlist_lang` use localized option lists. For each such field, ORSEE adds an entry under Options/Items for profile fields. There you can add, edit, delete, and order the available options. The internal ID of each option is stored in the participant table. The displayed label is taken from the localized language item. This allows the same stored participant value to be shown in different languages.

If the field is configured to use fixed order, the order on the items page determines the display order. Otherwise, values are sorted alphabetically.


### Fields to anonymize in anonymization bulk action

Options/Fields to anonymize in anonymization bulk action lets you configure which participant fields should be overwritten when using the bulk anonymization feature.

For each selected field, define the dummy value that should be written during anonymization. This feature is used from participant result lists via the bulk action `Anonymize profiles`.

Be careful: bulk anonymization is irreversible unless you restore a database backup.

### Legacy profile form template

Older ORSEE versions used an HTML-based participant profile template. This template can still be edited under Options/Participant profile form template (legacy). The legacy template contains HTML code and placeholders that ORSEE replaces at runtime. This will be kept for backward compatibility with upgraded systems for a few ORSEE versions, but then abandoned.

The main placeholders are:

##### Form fields
```text
#field_name#
```
If a participant profile field with MySQL column name `field_name` exists, ORSEE replaces the placeholder with the rendered form field.

##### Language symbols
```text
lang[lang_symbol_name]
```
ORSEE replaces this with the value of the corresponding language symbol in the current language.

##### Error highlighting
```text
#error_field_name#
```
If a compulsory or regular-expression validation rule fails for `field_name`, ORSEE replaces this placeholder with highlighting markup.

##### Conditional statements
```text
{ #some_condition# some content }
```
The content is shown only if the condition evaluates to true.

Common conditions are:
  * `#multiple_participant_languages_exist#`
  * `#is_admin#`
  * `#is_not_admin#`
  * `#is_subjectpool_X#`
  * `#is_part_create_form#`


