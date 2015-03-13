```
[Exposed=(Window)]
interface hwcrypto {
   Promise<any> getCertificate();
   Promise<any> sign(certificate, hash);
};
```

### `getCertificate()`
Returns a `Promise`, which:
- resolves with a certificate in hex
- rejects with one of the errors below

### `sign(certificate, hash)`
Parameters:
- `certificate`: a certificate in hex acquired with `getCertificate()`
- `hash`: a hash in hex, to be signed with the private key associated with the certificate

Returns a `Promise`, which:
- resolves with a signature in hex
- rejects with one of the errors below

See also:
- http://www.w3.org/TR/WebCryptoAPI/#dfn-SubtleCrypto-method-sign
- http://www.w3.org/TR/WebCryptoAPI/#sha-registration

## Error handling
- http://www.w3.org/TR/WebCryptoAPI/#SubtleCrypto-Exceptions
- see also: [[CurrentAPI#error-codes]]

In case of errors, the promises get rejected with and `Error` and message:
- `"user_cancel"` - user has explicitly cancelled the operation via GUI or via pinpad
- `"no_certificates"` - no certificates available for the plugin for listing
- `"invalid_argument"` - developer has sent an invalid argument to the API
- `"technical_error"` - unexpected technical error in the plugin
- `"no_implementation"` - no plugins or extensions found
- `"not_allowed"` - execution not allowed by policy (like not using https)

Under review:
- `"pin_blocked"` - the smart card is blocked

See also:
- https://code.google.com/p/chromium/issues/detail?id=362214#c7 (NotSupportedError for not_allowed)



