# What you need to know from the start #

Typesetter plugins can be installed in two ways: via remote or manual installation. Most users will normally choose the remote method, which  automatically fetches all required files directly from typesettercms.com and install them in a (randomly named) subdirectory of ‌/‌‌‌‌‌‌data/‌‌‌‌‌‌_addoncode. This, of course, only works with plugins already published on typesettercms.com

For our own development we choose the manual installation. All plugins available for remote installation can also be downloaded as ZIP archive from [typesettercms.com/Plugins](https://www.typesettercms.com/Plugins). For manual installation, the contents of the downloaded ZIP file must be extracted into the /addons directory of your typesetter installation. The 'Example' and 'Multi Site' folders already exist but the plugins are not installed by default. 

The main difference between remote and manual plugin installation is that Typesetter not only creates the required files and directories during remote installation, but also deletes them when the plugin is uninstalled. In addition, the plug-in files are replaced during a remote update. Neither of these happens with manually installed plugins in the /addons directory. Therefore your work is protected from accidental clicks (FYI: The same applies to themes in the /themes directory).

When we start creating a new plugin we will usually copy an existing one and modify it or build on it. If you have already created your own plugins, this will save you a lot of time.

But for our debut we're starting from scratch:

## Create a plugin directory ##

To get started, we first need to create a new plugin directory – e.g. `/‌addons/‌MyFirstPlugin`.

**Proceed to [Addon Dev – Addon.ini](https://github.com/Typesetter/Typesetter/wiki/Addon-Dev-%E2%80%93-Addon.ini)**
