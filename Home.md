## Contact types

All simple types which follow the `xxx:` format should _"just work"_. Examples: `mailto:`, `sip:`, `tel:`

The colon should be excluded when specifying these types in an import file.

Skype links are more complex are must be supported explicitly in code. When setting up an import file, use `skype-chat` and `skype-call`.

**Import file example that provides status-types for email & skype-chat:**<br />
`:StatusTypes`<br />
`#append`<br />
`name,sortOrder,hyperlinkPrefix`<br />
`Email,0,mailto`<br />
`Skype,1,skype-chat`<br />

**System is populated with two people and their email & skype contact addresses:**<br />
`:People`<br />
`#append`<br />
`name,statusName,address`<br />
`John Doe,Email,john.doe@gmail.com`<br />
`John Doe,Skype,john.doe`<br />
`Jane Smith,Email,jsmith@gmail.com`<br />
`Jane Smith,Skype,jane.smith`<br />

## Settings

`SettingsPassword` : The password to gain access to the settings page (defaults to 'admin').

`PageHeader` : The title displayed above the table of statuses.

`DailyStatusResetTime` : Time (on a daily basis) at which all status will be reset to inactive. Default value is `00:00` (midnight).