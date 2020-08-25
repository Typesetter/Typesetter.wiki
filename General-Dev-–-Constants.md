<table class="table table-bordered table-striped">
	<thead>
		<tr>
			<th scope="col">Constant Name</th>
			<th scope="col">Type</th>
			<th scope="col">Defined&nbsp;in</th>
			<th scope="col">Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td><em>addon_browse_path</em></td>
			<td>string</td>
			<td>/include/common.php</td>
			<td>Used for remote processes.</td>
		</tr>
		<tr>
			<td><em>CMS_NAME</em></td>
			<td>string</td>
			<td>/include/common.php</td>
			<td>Defaults to 'Typesetter'.</td>
		</tr>
		<tr>
			<td><em>CMS_DOMAIN</em></td>
			<td>string</td>
			<td>/include/common.php</td>
			<td>Web address (URL) of Typesetter CMS.<br>
			Defaults to 'https://www.typesettercms.com'</td>
		</tr>
		<tr>
			<td><em>CMS_READABLE_DOMAIN</em></td>
			<td>string</td>
			<td>/include/common.php</td>
			<td>Defaults to 'TypesetterCMS.com'</td>
		</tr>
		<tr>
			<td><em>create_css_sourcemaps</em></td>
			<td>boolean</td>
			<td>/gpconfig.php</td>
			<td><em>true</em> to create Scss and LESS source maps. Defaults to <em>undefined</em></td>
		</tr>
		<tr>
			<td><em>debug_path</td>
			<td>string</td>
			<td>/include/common.php</td>
			<td>Used for remote JavaScript debugging</td>
		</tr>
		<tr>
			<td><em>gpdebug</em></td>
			<td>boolean</td>
			<td>/gpconfig.php</td>
			<td><em>true</em> will make Typesetter 'verbose' about PHP errors, warnings and notices &ndash; recommended while developing addons or themes. Defaults to <em>false</em>.</td>
		</tr>
		<tr>
			<td><em>gpdebugjs</em></td>
			<td>boolean</td>
			<td>/gpconfig.php</td>
			<td>For sole JavaScript debugging. Defaults to the value of gpdebug.</td>
		</tr>
		<tr>
			<td><em>gpversion</em></td>
			<td>string</td>
			<td>/include/common.php</td>
			<td>CMS version number, e.g. '5.0.3'</td>
		</tr>
		<tr>
			<td><em>gp_backup_limit</em></td>
			<td>integer</td>
			<td>/gpconfig.php</td>
			<td>Maximum number of page revisions stored in the Revision History. Defaults to 30</td>
		</tr>
		<tr>
			<td><em>gp_browser_auth</em></td>
			<td>boolean</td>
			<td>/gpconfig.php</td>
			<td>Adds security by requiring a static browser identity for user sessions. <em>true</em> may cause login issues. Defaults to <em>false</em> since Typesetter 2.3.2</td>
		</tr>
		<tr>
			<td><em>gp_chmod_dir</em></td>
			<td>integer</td>
			<td>/gpconfig.php</td>
			<td>Data folder permissions. Defaults to 0755</td>
		</tr>
		<tr>
			<td><em>gp_chmod_file</em></td>
			<td>integer</td>
			<td>/gpconfig.php</td>
			<td>Data file permissions. Defaults to 0666</td>
		</tr>
		<tr>
			<td><em>gp_cookie_cmd</em></td>
			<td>&nbsp;</td>
			<td>/include/common.php,<br>
			/include/image.php</td>
			<td><em>true</em> required for receiving arguments from JavaScript without using variables in the $_GET request.</td>
		</tr>
		<tr>
			<td><em>gp_default_theme</em></td>
			<td>string</td>
			<td>/gpconfig.php,<br>
			/include/common.php</td>
			<td>Fallback theme if user theme becomes unavailable.<br>
			Defaults to 'Bootstrap4/footer'</td>
		</tr>
		<tr>
			<td><em>gp_has_lock</em></td>
			<td>boolean</td>
			<td>/include/tool/Files.php</td>
			<td>File lock status.</td>
		</tr>
		<tr>
			<td><em>gp_index_filenames</em></td>
			<td>boolean</td>
			<td>/gpconfig.php</td>
			<td>Defaults to <em>true</em></td>
		</tr>
		<tr>
			<td><em>gp_lock_time</em></td>
			<td>integer</td>
			<td>/include/tool/Session.php</td>
			<td>Admin lock time. Defaults to 900 (seconds = 15 minutes).</td>
		</tr>
		<tr>
			<td><em>gp_max_menu_level</em></td>
			<td>integer</td>
			<td>/include/admin/Menu.php</td>
			<td>Maximum menu hierarchy level. Defaults to 6</td>
		</tr>
		<tr>
			<td><em>gp_nonce_algo</em></td>
			<td>string</td>
			<td>/gpconfig.php</td>
			<td>Defaults to 'sha512'</td>
		</tr>
		<tr>
			<td><em>gp_random</em></td>
			<td>string</td>
			<td>/include/common.php</td>
			<td>A random alphanumerical string (40 characters)</td>
		</tr>
		<tr>
			<td><em>gp_remote_plugins,<br>
			gp_remote_themes,<br>
			gp_remote_update</em></td>
			<td>boolean</td>
			<td>/gpconfig.php</td>
			<td><em>false</em> disables installation/updates of remote addons, themes and CMS core.</td>
		</tr>
		<tr>
			<td><em>gp_restrict_uploads</em></td>
			<td>boolean</td>
			<td>/gpconfig.php</td>
			<td><em>true</em> to prevent uploadiong of potentially dangerous files (e.g. *.php). Defaults to <em>true</em></td>
		</tr>
		<tr>
			<td><em>gp_require_encrypt</em></td>
			<td>boolean</td>
			<td>/gpconfig.php</td>
			<td>If defined <em>true</em> unencrypted login attempts will fail.<br>
			Defaults to <em>false.</em></td>
		</tr>
		<tr>
			<td><em>gp_unique_addons</em></td>
			<td>boolean</td>
			<td>/gpconfig.php</a></td>
			<td><em>true</em> displays only the latest version of an addon (plugin or theme). Defaults to <em>false</em></td>
		</tr>
		<tr>
			<td><em>gp_safe_mode</em></td>
			<td>boolean</td>
			<td>/gpconfig.php</td>
			<td><em>true</em> will prevent loading of addons. Defaults to <em>false</em></td>
		</tr>
		<tr>
			<td><em>gp_session_cookie</em></td>
			<td>string</td>
			<td>/include/tool/Session.php, /include/install/Tools.php</td>
			<td>Session Cookie name</td>
		</tr>
		<tr>
			<td><em>gp_start_time</em></td>
			<td>integer</td>
			<td>/include/main.php</td>
			<td>Required for performance measurement.</td>
		</tr>
		<tr>
			<td><em>is_running</em></td>
			<td>boolean</td>
			<td>/include/main.php,<br>
			/install/update.php,<br>
			/include/image.php</td>
			<td>If not defined <em>true</em> most CMS scripts will instantly exit</td>
		</tr>
		<tr>
			<td><em>load_css_in_body</em></td>
			<td>boolean</td>
			<td>/gpconfig.php</td>
			<td>If defined <em>true</em>, css stylesheets will only be loaded at the end of the &lt;body&gt; tag. Defaults to <em>undefined</td>
		</tr>
		<tr>
			<td><em>notify_deprecated</em></td>
			<td>boolean</td>
			<td>/gpconfig.php</td>
			<td>Show notifications of deprecated addons. Defaults to <em>true</em></td>
		</tr>
		<tr>
			<td><em>service_provider_id</em></td>
			<td>string</td>
			<td>/gpconfig.php</td>
			<td>Add your service provider id for tracking and to increase service provider activity level. Defaults to <em>false</em>.</td>
		</tr>
	</tbody>
</table>