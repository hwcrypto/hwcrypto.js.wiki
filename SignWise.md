# SignWise plugin
- As implemented by: https://github.com/open-eid/browser-token-signing
- MIME type: `application/x-signwiseplugin`
- Synchronous interface
- Calling website needs to embed the plugin invocation code into the website, with something like:
 - `<object id="signwiseplugin" type="application/x-signwiseplugin"/>`
- Result of functions is available from `plugin.result`
- Supports only single card (does not work with multiple inserted cards)
- Does not have privacy (certificate is sent to the service without user consent)
- Supports pin pad


## NPAPI style (synchronous)
Assumes that the plugin reference is fetched by something like:
    
    var plugin = document.getElementById("signwiseplugin");

### `plugin.version`
Contains the version string of the plugin (variable, not function)

- sample
  - `window.alert(plugin.result);`

### `plugin.getSigningCertificate()`
Gets the signing certificate of the inserted smart card as Hex encoded string

- arguments
  - none
- returns
  - `true` or `false`
- sample
  - `plugin.getSigningCertificate(); window.alert(plugin.result);`

### `plugin.sign()`
Asks the PIN from the user and calculates a signature of a hash
- arguments
  - language
  - hash
  - hashype
- returns
  - `true` or `false`
- example
  - `plugin.sign('en', '0A..0F', 'sha1'); window.alert(plugin.result);`


## Chrome Native Client
Similar to synchronous interface, except a callback with (error, result) arguments is appended to the signature:
- `s = new SignWiseChromePlugin();`
  - `s.getVersion(function(error, result))`
  - `s.getSigningCertificate(function(error, result))`
  - `s.sign(language, hash, hashtype, function(error, result))`