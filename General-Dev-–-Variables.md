### Use `global $variable_name;` in your functions to access them. ###

<h3>Common Variables</h3>

<table class="table table-bordered table-striped">
	<thead>
		<tr>
			<th scope="col">Variable Name</th>
			<th scope="col">Type</th>
			<th scope="col">Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td><em>$config</em></td>
			<td>array</td>
			<td>Array of the CMS main configuration</td>
		</tr>
		<tr>
			<td><em>$dataDir</em></td>
			<td>string</td>
			<td>Absolute file system path to your Typesetter installation.<br>
			Usually sth. like '/var/www/html' or '/home/user234/www'</td>
		</tr>
		<tr>
			<td><em>$dirPrefix</em></td>
			<td>string</td>
			<td>Subdirectory/subdirecories part of the Typesetter installation relative to the webhosts Document Root. If Typesetter is installed in a subdirecory, e.g.&nbsp; '/var/www/html/<strong>Typesetter/Test/</strong>[cms files here]' and the web URL is 'http://my.domain.name/<strong>Typesetter/Test</strong>', $dirPrefix will be '<strong>Typesetter/Test</strong>'. Empty if installed in the Document Root.</td>
		</tr>
		<tr>
			<td><em>$get_all_gadgets_called</em></td>
			<td>boolean</td>
			<td>Indicates if \gp\tool\Output::GetAllGadgets() was called, usually in template.php</td>
		</tr>
		<tr>
			<td><em>$gpAdmin</em></td>
			<td>array</td>
			<td>Array of information about the current logged-in user. <em>NULL </em>if not logged-in.</td>
		</tr>
		<tr>
			<td><em>$gp_admin_html</em></td>
			<td>string</td>
			<td>HTML of all of Typesetter’s Admin UI elements. <em>NULL </em>if not logged-in.</td>
		</tr>
		<tr>
			<td><em>$GP_ARRANGE</em></td>
			<td>boolean</td>
			<td><em>true</em> if a menu can be moved or deleted in a theme using Layout Editor. Normally <em>false</em> by default in most themes in order to prevent accidential deletion of the main navigation. See template.php of your theme.</td>
		</tr>
		<tr>
			<td><em>$GP_GETALLGADGETS</em></td>
			<td>boolean</td>
			<td>Normally used in a theme's settings.php file to define if all available Gadgets should be loaded by default.</td>
		</tr>
		<tr>
			<td><em>$gp_index</em></td>
			<td>array</td>
			<td>Array of page titles as keys and page indexes as values. Sth. like …
			<pre>array(
   'Home' =&gt; 'a',
   'About' =&gt; 'b',
   'Child_Page' =&gt; 'c',
   'Site_Map' =&gt; 'special_site_map', 
   […]
)</pre>
			</td>
		</tr>
		<tr>
			<td><em>$gpLayouts</em></td>
			<td>array</td>
			<td>Array of information about currently installed Layouts</td>
		</tr>
		<tr>
			<td><em>$gp_menu</em></td>
			<td>array</td>
			<td>
			<p>Array of page indexes and levels in the Main Menu. Sth. like …</p>
			<pre>array( 
    'a' =&gt; array( 'level' =&gt; '0' ), 
    'b' =&gt; array( 'level' =&gt; '0' ), 
    'c' =&gt; array( 'level' =&gt; '1' ),
    […]
)
</pre>
			</td>
		</tr>
		<tr>
			<td><em>$GP_MENU_CLASS</em></td>
			<td>string</td>
			<td>CSS class name of a menu's topmost &lt;ul&gt; element. Defaults to 'menu_top' but is usually overridden by Bootstrap-based themes. Only available late, when template.php is processed.</td>
		</tr>
		<tr>
			<td><em>$GP_MENU_CLASSES</em></td>
			<td>array</td>
			<td>Array that defines CSS class name for a menu's html elements (&lt;ul&gt;, &lt;li&gt; and &lt;a&gt; tags). Normally only used in template.php prior to menu output.</td>
		</tr>
		<tr>
			<td><em>$GP_MENU_LINKS</em></td>
			<td>string</td>
			<td>Used for link formatting in menus. Defaults to ```<a href="{$href_text}" title="{$title}"{$attr}>{$label}</a>``` but can be overridden in template.php, e.g. in order to prevent rendering title attributes.</td>
		</tr>
		<tr>
			<td><em>$gp_not_writable</em></td>
			<td>array</td>
			<td>Array of not writable files. Used for error message output.</td>
		</tr>
		<tr>
			<td><em>$gpOutConf</em></td>
			<td>array</td>
			<td>Array with information about available menu configurations.</td>
		</tr>
		<tr>
			<td><em>$gp_titles</em></td>
			<td>array</td>
			<td>
			<p>Array with information about all (non-admin) pages' indexes, labels, types, layouts and visibility. Looks like …</p>
			<pre>array(
  'a' =&gt; array(
    'label' =&gt; 'Home',
    'type' =&gt; 'text' 
  ),
  'b' =&gt; array(
    'label' =&gt; 'About',
    'type' =&gt; 'text'
  ),
  […],
 'f' =&gt; array(
   'label' =&gt; 'Hidden',
   'type' =&gt; 'text',
   'vis' =&gt; 'private'
  ),
  'special_contact' =&gt; array( 
    'type' =&gt; 'special', 
    'label' =&gt; 'Contact' 
  ),
  […]
)</pre>
			</td>
		</tr>
		<tr>
			<td><em>$langmessage</em></td>
			<td>array</td>
			<td>Predefined terms in the configured user interface language.</td>
		</tr>
		<tr>
			<td><em>$languages</em></td>
			<td>array</td>
			<td>Available languages Typesetter has a translation for.</td>
		</tr>
		<tr>
			<td><em>$linkPrefix</em></td>
			<td>string</td>
			<td>Similar to $dirPrefix when Typesetter is installed in a subdirectory.<br>
			Contains '/index.php' if URL rewriting (see Settings ⇒ Permalinks) is disabled or unavailable.</td>
		</tr>
		<tr>
			<td><em>$page</em></td>
			<td>object</td>
			<td>See <a href="https://github.com/Typesetter/Typesetter/wiki/General-Dev-–-The-$page-object">The $page object</a></td>
		</tr>
		<tr>
			<td><em>$wbMessageBuffer</em></td>
			<td>array</td>
			<td>Array of messages to be shown in the yellow slide-down message bar.</td>
		</tr>
	</tbody>
</table>