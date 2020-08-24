# Output functions #

## Can be called from template.php ##

* GetAdminLink($messages=true)  
			Outputs the sitemap link, admin login/logout link, powered by link and messages
			Example: `gpOutput::GetAdminLink();`

* GetSitemapLink()  
			Outputs only the sitemap link
			Example: `gpOutput::GetSitemapLink();`


* GetLoginLink($force_show=false)  
			Outputs only the login/logout link. force_show=true allows to ignore site settings
			Example: `gpOutput::GetLoginLink();`


* GetPoweredByLink($always_show=false)  
			Outputs only the powered_by link
			Example: `gpOutput::GetPoweredByLink(true);`
