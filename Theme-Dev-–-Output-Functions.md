# Output functions #

Can be called from template.php

### GetAdminLink() ###
Outputs Powered By Link, Login/Logout link, Powered By Link and the messages container.
Optional parameter: `boolean`, `false` will suppress the output of messages. Use `echo GetMessages();` elsewhere in such cases! Defaults to `true`. 
Example: `gpOutput::GetAdminLink();`


### GetSitemapLink() ###
Outputs the link to the Site Map page.
Example: `gpOutput::GetSitemapLink();`


### GetLoginLink() ###
Outputs only the login/logout link.
Optional parameter: `boolean`, `true` will overrule the configuration setting 'Show Login Link'. Defaults to `false`.
Example: `gpOutput::GetLoginLink();`


### GetPoweredByLink() ###
Outputs only the 'Powered By' link on the home page.
Optional parameter: `boolean`, `true` will output the links on all pages, not only the home page. Defaults to `false`.
Example: `gpOutput::GetPoweredByLink(true);`


### GetGadget() ###
Outputs a Gadget.
Example: `gpOutput::GetGadget('Search');`


### Get() ###
Common output function...

Example: `gpOutput::Get('Menu');`

…

