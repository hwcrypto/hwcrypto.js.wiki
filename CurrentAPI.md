**NB!** This page is not to be used as a reference documentation or for crating web applications, it is here for purely historical and concentrated informational purposes.

# Current NPAPI-style plugins
- As implemented by: https://github.com/open-eid/browser-token-signing
- MIME type: `application/x-digidoc`
- Synchronous interface
- Calling website needs to embed the plugin invocation code into the website, with something like:
 - `<object id="IdCardSigning" type="application/x-digidoc"/>`
- Talk via various backends to supported tokens (PKCS#11 and CryptoAPI)

### `plugin.getVersion()`
Returns the version of the native plugin.

- arguments
 - none
- returns
 - String: version string of the plugin (informative only)

### `plugin.getCertificate()`

Native plugin displays a certificate selection window where the user can select the certificate he/she would like to use on the website. Certificates are listed from a pre-configured PKCS#11 module or Windows certificate store.

- arguments
 - none
- returns
 - String: opaque identifier of the user-selected certificate (in real life: md5 of the certificate)


### `plugin.sign(id, hash)`
Signs the `hash` with the certificate with the specified `id`.

- arguments
 - String `id`: opaque identifier for a key/certificate pair. Normally fetched with `getCertificate()`.
 - String `hash`: the hash to be signed, represented as a hex string
- returns
 - String: resulting signature, represented as a hex string


# Chrome Native Client extension
- As implemented by: https://github.com/open-eid/chrome-token-signing

Native Client provides the same API but with success/failure callbacks appended to function signatures and the functionality hidden behind a `IdCardPluginHandler(lang)` class:
- `plugin = IdCardPluginHandler('est');`
 - `plugin.getVersion(success, failure)`
 - `plugin.getCertificate(success, failure)`
 - `plugin.sign(id, hash, success, failure)`


# Background reading:
- http://www.firebreath.org/display/documentation/Browser+Plugins+in+a+post-NPAPI+world
- http://www.chromium.org/developers/npapi-deprecation