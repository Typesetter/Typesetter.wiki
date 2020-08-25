# What you need to know from the start #

Typesetter plugins can be installed in two ways: via remote or manual installation. Most users will normally choose the former method, which will automatically fetch all required files directly from typesettercms.com and install them in a (randomly named) subdirectory of ‌/‌‌‌‌‌‌data/‌‌‌‌‌‌_addoncode. This, of course, only applies to plugins published on typesettercms.com

For our own development we choose the manual approach. All plugins available for remote installation can also be downloaded as ZIP archive from [typesettercms.com/Plugins](https://www.typesettercms.com/Plugins). Manual installation requires to extract the content of the downloaded ZIP to the /‌‌‌‌‌‌addons directory of your Typesetter installation. 'Example' and 'Multi Site' are already there, although not installed by default.

The major difference between remote and manual plugin installations is that Typesetter will not only create the needed files and directories during remote installation but will also delete them again when the plugin is uninstalled, or overwrite them when performing a remote update. Neither happens with manually installed plugins in the /‌‌‌‌‌‌‌addons directory. Therefore your work will be safe from any accidental clicks (FYI: similar also applies to themes in the /themes directory).

Normally, when we start a new plugin, we will most likely copy an existing one and modify or build upon it. Once you have already created some plugins yourself, this will save you a lot of time.

But for our firstling, we start from scratch:

## Create a plugin directory ##

To get started, we first need to create a new plugin directory – let's use it‌ `/‌addons/‌MyFirstPlugin`.

**Proceed to [Addon Dev – Addon.ini](https://github.com/Typesetter/Typesetter/wiki/Addon-Dev-%E2%80%93-Addon.ini)**
