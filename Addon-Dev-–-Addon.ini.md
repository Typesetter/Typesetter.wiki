## The mandatory Addon.ini ##

Addon.ini contains essential information that Typesetter needs to know. Create this file in your plugin directory.

##### Content of Addon.ini, Part 1 #####
```ini
Addon_Name = 'My First Plugin'
;Addon_Unique_ID = 999
Addon_Version = 1.0
min_gpeasy_version = 5.1
About = 'My first Typesetter Plugin.'
  
```
  
### Addon_Name ###

The name of your plugin as it appears in the admin interface. If you want to use non-ASCII characters, make sure Addon.ini is stored in UTF-8 encoding (as you should always do with any typesetter script).

### Addon_Unique_ID ###

This numerical value will only be used once you publish your plugin on typesettercms.com. You will receive an ID during the publishing process. As long as you don't have an ID just keep this line commented with a leading `;` or `#`.

### Addon_Version ###

It's up to you whether you prefer to start with version 1.0 or 0.1-a1. After the installation, Typesetter tracks the plugin version and suggests updating the plugin if the version number differs from the currently installed one.

### min_gpeasy_version ###

This will tell Typesetter if the plugin is compatible with earlier CMS versions. The term 'gpeasy' derives from Typesetter's former name 'gpEasy'. If your plugin tries to call hooks or functions not available in earlier versions, it will cause errors. Use your current Typesetter version number if you are in doubt.

### About ###

Describe the purpose of the plugin and everything you want potential users to know before installing it. The About text will be shown prior to installation and later on the dashboard. You may use HTML markup, e.g. to emphasize important parts.

**Continue reading [Addon Dev – Plugin Pages](https://github.com/Typesetter/Typesetter/wiki/Addon-Dev-%E2%80%93-Plugin-Pages)**