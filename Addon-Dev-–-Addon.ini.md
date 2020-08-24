## The mandatory Addon.ini ##

Addon.ini contains a few but essential information that Typesetter needs to know. Create it in your plugin directory.

##### Content of Addon.ini, Part 1 #####
```ini
Addon_Name = 'My First Plugin'
;Addon_Unique_ID = 999
Addon_Version = 1.0
min_gpeasy_version = 5.1
About = 'My first Typesetter Plugin.'
  
```
  
### Addon_Name ###

The name of your plugin, as it will appear in the admin user interface. If you are going to use non-ASCII characters, make sure to save Addon.ini UTF-8 encoded (as you always should do for any Typesetter script).

### Addon_Unique_ID ###

This numerical value will only be used once you publish your plugin on typesettercms.com. You will receive an ID during the publishing process. Just keep this line commented-out with a leading `;` or `#` as long as you have no ID.

### Addon_Version ###

It's up to you if you prefer to start with version 1.0 or 0.1-a1. Once installed, Typesetter will keep track of the plugin version and will notify logged-in users if the version number differs from the currently installed one – and suggest to update the plugin in case.

### min_gpeasy_version ###

This will tell Typesetter if the plugin is compatible with earlier CMS versions. The term 'gpeasy' derives from Typesetter's former name 'gpEasy'. If your plugin is calling hooks or functions not available in earlier versions, it will cause errors. Use your current Typesetter version number if you are in doubt.

### About ###

Describe the purpose of the plugin and everything you want potential users to know before installing it. The About text will be shown prior to installation and later on the dashboard. You may use HTML markup, e.g. to emphasize important parts.

Continue reading here [Addon Dev – Plugin Pages](https://github.com/Typesetter/Typesetter/wiki/Addon-Dev-%E2%80%93-Plugin-Pages)