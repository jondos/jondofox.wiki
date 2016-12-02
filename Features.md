NOTE: This add-on is still work-in-progress. We will add a lot of more features. The official release date for a stable version will be at the end of 2016.

Every feature of the add-on may be individually switched off. So if a setting causes problems for you, you may tell us and skip it until we find a more compatible solution.

## Major features

### Default mode and privacy-aware mode auto recognition
* Activates all security features and proxy settings if at least one private tab is available (privacy-aware mode, "PA-mode").
* Otherwise, the extension does nothing (except for preferences that would require a restart = "fixed prefs"), and the normal (possibly insecure) browser and user settings are restored (default mode).
* Has option to always force private browsing mode for all tabs/windows (what would always activate the PA-mode).
* https://bugtracker.anonymous-proxy-servers.net/issues/1196

### Proxy settings
* Supports the following proxies: None, Tor, JonDo, Custom (manual proxy settings)
* https://bugtracker.anonymous-proxy-servers.net/issues/1197

### Authentication ID protection
* Prevents that 3rd party sites may use Basic Authentication headers to track a user over different website domains.
* https://bugtracker.anonymous-proxy-servers.net/issues/983

## Basic Security Settings

These settings should be always on in PA-mode. Only in very few cases, they might have an influence on web site functionality.

### Disable SSL session identifier
`security.ssl.disable_session_identifiers : true (fixed)`
* Prevents the user to be recognized by the same (first or third-party) page on later visits using an already established SSL connection. 
* https://bugtracker.anonymous-proxy-servers.net/issues/1233

### Restrict tab session history
`browser.sessionhistory.max_entries : 2`
* Prevents a website from recognizing how many pages a user has visited before in the current tab.
* https://bugtracker.anonymous-proxy-servers.net/issues/1233

### Disable WebGL
`webgl.disabled : true`
* Prevents sending an identifying graphics hardware profile.
* https://bugtracker.anonymous-proxy-servers.net/issues/1233 

### Header Standardization

`Encoding : "gzip, deflate"`

`User-Agent : "Mozilla/5.0 (X11; Linux i686; rv:38.0) Gecko/20100101 Firefox/38.0"`

`Language : "en-US,en"`

`Content-Type : "text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8"`

`do-not-track : 1`
* Prevents websites from making a header profile.
* https://bugtracker.anonymous-proxy-servers.net/issues/1232

## Advanced Security Settings

Advanced settings may lead to minor display problems on some web sites, but typically they are not critical for the functionality.

### Prevent font recognition
`font.blacklist.underline_offset : "" (fixed)`

`browser.display.use_document_fonts : 0`

`font.name.sans-serif.x-western : "Liberation Sans" `

`font.name.serif.x-western : "Liberation Sans"`

* Prevents websites from getting a font profile.
* https://bugtracker.anonymous-proxy-servers.net/issues/1193

### Cache-Protection (e-tags)
Cleans the cache for third-party sites. Prevents etags to be used as third-party tracking.
Control setting: extensions.jondofox.protect_cache_etags 