# Current NPAPI plugins
## `plugin.getVersion()`
Returns the version of the native plugin.

- arguments
 - none
- returns
 - String: version string of the plugin (informative only)



## `plugin.getCertificate()`

Native plugin displays a certificate selection window where the user can select the certificate he/she would like to use on the website. Certificates are listed from a pre-configured PKCS#11 module or Windows certificate store.

- arguments
 - none
- returns
 - String: opaque identifier of the user-selected certificate (in real life: md5 of the certificate)


## `plugin.sign(id, hash)`
Signs the `hash` with the certificate with the specified `id`.

- arguments
 - String `id`: opaque identifier for a key/certificate pair. Normally fetched with `getCertificate()`.
 - String `hash`: the hash to be signed, represented as a hex string
- returns
 - String: resulting signature, represented as a hex string
