## Major features

### Authentication ID protection
* Prevents that 3rd party sites may use Basic Authentication headers to track a user over different website domains.

### Proxy settings
* Supports the following proxies: None, Tor, JonDo, Custom (manual proxy settings)


## Config settings

### Disable SSL session identifier
`security.ssl.disable_session_identifiers : true (fixed)`
* Prevents the user to be recognized by the same (first or third-party) page on later visits using an already established SSL connection. 

### Prevent font recognition
`browser.display.use_document_fonts : 0`
`font.blacklist.underline_offset : "" (fixed)`
`font.name.sans-serif.x-western : "Liberation Sans" `
`font.name.serif.x-western : "Liberation Sans"`

### Restrict tab session history
`browser.sessionhistory.max_entries : 2`
* Prevents a website from recognizing how many pages a user has visited before in the current tab.

### Disable WebGL
`webgl.disabled : true`
* Prevents from getting an identifying graphics profile of the users's browser and system
