# TeamTracker

## Contact types

All simple types which follow the `xxx:` format should _"just work"_. Examples: `mailto:`, `sip:`, `tel:`

The colon should be excluded when specifying these types in an import file.

Skype links are more complex are must be supported explicitly in code. When setting up an import file, use `skype-chat` and `skype-call`.

## Settings

`SettingsPassword` : The password to gain access to the settings page (defaults to 'admin').

`PageHeader` : The title displayed above the table of statuses.