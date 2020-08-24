## Plugin Pages ##

Typesetter plugins may hook into CMS generated output in many ways but mostly they will also generate some own output. This can be so-called _Gadgets_, plugin-based custom _section types_, plugin-generated _Special Pages_ or _Admin Pages_. First of all, we will cover the latter two…

### Special_Link ###

A 'Special_Link' section in Addon.ini will tell Typesetter that the plugin generates a Special Page. This page will be available once the plugin is installed and can be added to a menu or linked otherwise. Plugins may generate multiple Special Pages. For now, we limit ourselves to one.

##### Content of Addon.ini, Part 2 #####
```ini
[Special_Link:MyFirstPlugin_Special_Page]
label = 'My First Plugin - Special Page'
script = Special.php
  
```

#### Ini Sections ####

ini sections are defined in square brackets. The 'Special_Link:' part will tell Typesetter that the following keys are about a Special Page, 'MyFirstPlugin_Special_Page' defines the page slug (URL part). The page slug has to be unique and must not already be used by an existing page or a different plugin.

#### label ####

The value 'My first Plugin - Special Page' will be the page label. Page labels will be used in menus and as part of the &lt;title&gt; tag of the &lt;head&gt; section when the page is viewed. The label doesn't have to be unique and may be arbitrary text. But do yourself a favor and avoid the characters `{` `}` `<` `>` `#` and `?` (and also keep it below 40 characters).

#### script ####

The value of the 'script' key tells Typesetter which PHP script to load when the page is displayed. Its file path is relative to the addon directory.

### Create new Special.php Script File ###

So we need to create a new `Special.php` file here and add some lines of PHP:

##### Content of Special.php #####

```php
<?php 
 
defined('is_running') or die('Not an entry point...');
 
echo '<h2>A Special Page</h2>';
echo '<p>This page was created by my first Typesetter plugin. Yippee ki-yay!</p>';
  
```
  
  
<blockquote>
<h3>Notes</h3>

* Always use `<?php` starting tags in your scripts. Do not use short `<?` tags – they may or may not work elsewhere and are considered deprecated for good reasons.
* The line `defined('is_running') or die('Not an entry point...');` ensures that the script can only be called by Typesetter and cannot be accessed directly. It is recommended to always include this line at the top of PHP scripts inside Typesetter context, unless you have good reasons not to.
* Always omit the closing `?>` PHP tag at the end of the file unless you want to output plain text/HTML afterwards.
* Always consider file names case sensitive. If you are developing on a (local) Windows server, you won't notice case mismatches – but you certainly will, once your plugin has to work on Linux, Mac OS or other Posix systems.
</blockquote>
  

### Admin_Link ###

Admin Links will define pages that are only accessible for logged-in users (AKA 'admins'). You will normally use such Admin Pages for plugin configuration purposes but of course they may also contain other things. Admin_Links are defined similar to Special_Links:

##### Content of Addon.ini, Part 3 #####
```ini  
[Admin_Link:Admin_MyFirstPlugin]
label = 'MyFirstPlugin Settings'
script = Admin.php
  
```
  
#### Section, label, script ####

We already know how to define a new ini-section. Now we use 'Admin_Link:Admin_MyFirstPlugin' inside the square bracktes. The 'label' and 'script' keys are as we already know them.

### Create a new Admin.php Script file ###

##### Content of Admin.php #####
```php
<?php 
 
defined('is_running') or die('Not an entry point...');
 
echo '<h2>My First Plugin &raquo; Settings</h2>';
echo '<p>This is the configuration page of my first Typesetter plugin. </p>';
  
```
  
‌### Ready to install ###

At this point you may already install your plugin via Typesetter's Admin Toolbox -> Plugins -> Manage -> Available. Of course this plugin yet doesn't do much and the Admin Page won't actually have configuration options but, hey, we have already covered the very basics steps.
  

<blockquote>
<h3>UPGRADE</h3>
You may always change the code of installed plugins. Sometimes you will need to click the 'Upgrade' link on the 'Plugins -> Manage' admin page in order to activate new parts. There are also cases where un-/re-installation is required. Just try it yourself.
</blockquote>
  
