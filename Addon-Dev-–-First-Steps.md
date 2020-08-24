# What you need to know from the start #

Typesetter plugins can be installed in two ways: via remote or manual installation. Most users will normally choose the former method, which will automatically fetch all required files directly from typesettercms.com and install them in a (randomly named) subdirectory of ‌/‌‌‌‌‌‌data/‌‌‌‌‌‌_addoncode. This, of course, only applies to plugins published on typesettercms.com

For our own development we choose the manual approach. All plugins available for remote installation can also be downloaded as ZIP archive from ‌‌ typesettercms.com/Plugins. Manual installation requires to extract the content of the downloaded ZIP to the /‌‌‌‌‌‌addons directory of your Typesetter installation. 'Example' and 'Multi Site' are already there, although not installed by default.

The major difference between remote and manual plugin installations is that Typesetter will not only create the needed files and directories during remote installation but will also delete them again when uninstalled, or overwrite them when upgrading. Neither happens with manually installed plugins in the /‌‌‌‌‌‌‌addons directory. Therefore your work will be safe from any accidental clicks (FYI: similar also applies to manually installed themes).

Normally, when we start a new plugin, we will most likely take an existing one and modify or build upon it. Once you have already created other plugins yourself, this will save you a lot of time.

But for our firstling, let's start from scratch:

## Create a plugin directory ##

To get started, we first need to create a new plugin directory – let's use it‌ `/‌addons/‌MyFirstPlugin`.

## The mandatory Addon.ini ##

Second, we need to create the ‌`Addon.ini` file, which is a simple text file that contains a few but essential information Typesetter needs to know. 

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

This numerical value will only be used once you publish your plugin on typesettercms.com. You will get an ID assigned in the course of the publishing process. Just keep this line commented with a leading `;` or `#` as long as you haven't done so.

### Addon_Version ###

It's up to you if you prefer to start with version 1.0 or 0.1-a1. Once installed, Typesetter will keep track of the plugin version and will notify logged-in users if the version number differs from the currently installed one – and suggest to update the plugin in case.

### min_gpeasy_version ###

This will tell Typesetter if the plugin is compatible with earlier CMS versions. The term 'gpeasy' derives from Typesetter's former name 'gpEasy'. If your plugin is calling hooks or functions not available in earlier versions, it will cause errors. Use your current Typesetter version number if you are in doubt.

### About ###

Describe the purpose of the plugin and everything you want potential users to know before installing it. The About text will be shown prior to installation and later on the dashboard. You may use HTML markup, e.g. to emphasize important parts.

To be continued…