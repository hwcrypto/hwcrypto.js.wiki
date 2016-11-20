# OpenID ID tokens signed with X509 smart cards inside browsers
## Background
For various reasons (poor UX, resistance from browser vendors, lack of support on mobile platforms, server configuration requirements etc) using TLS CCA (Client Certificate Authentication) for end-user authentication with eID smart cards is not feasible in the long run, even if this type of session establishment has desirable security properties (like implicit MITM protection).

Current alternative efforts that have potential horizontal reach, seem to focus around IdP-s (3rd party service providers), XML based schemes (SAML2, ISO 24727 etc), low level "PKCS#11 style API-s" or require an all-in commitment to a very different scheme like FIDO. Initiatives like WebCryptoAPI this far have failed to deliver, no support for existing infrastructure (hardware tokens with pre-distributed, cross-origin keys) is planned.

Having simple, web-scale implementations these days usually means omitting overly complex architectures and XML in favour of JSON and one of the requirements for a fail-safe solution is to be able to function without a dependence on an on-line third party.

Thus it seems sensible to define an authentication scheme that relies on client-side capability of providing JWT ID tokens with authentication information to websites, and to define requirements for client and server side implementations.

Much like the situation with online signature schemes is a messy, fragmented zoo (retired Java applets, ActiveX components, NPAPI plugins, native messaging extensions, localhost services etc, all with different interfaces on different platforms) there do exist implementations right now that implement some sort of authentication capabilities as well, but there is no visible standardization effort.

This does make the server-side a bit more complex, but also more transparent, as the authentication step is also more explicit than with TLS, which is often implemented implicitly in an off-load appliance and not in the application itself.

The outcome of this effort will be a JavaScript library/API for website developers to call, to get browser extension generated [JWT ID tokens](http://openid.net/specs/openid-connect-core-1_0.html#IDToken), signed by PKI eID smart cards with X509 certificates. Similar tokens could be issued by a locally running [self-hosted OpenID Connect provider](http://openid.net/specs/openid-connect-core-1_0.html#SelfIssued)

## Sample usage session
### Calling on `https://example.com/`
```js
hwcrypto.authenticate('NONCEVALUE'); // returns a Promise
                                     // that resolves to a JWT token
```
### Sample token
#### Header:
```json
{
 "typ":"JWT",
 "alg":"RS256",
 "x5c":{"aslkdjasldjalskdjalksdjlaksjdalksjdlaksjd"}
}
```
* Remark about `"x5c"`: while OpenID Connect Core tells that "ID Tokens SHOULD NOT use the JWS x5c Header Parameter field", the possibility and need to relay the used certificate in the same message justifies ignoring the suggestion.
* Remark about `"alg"`: algorithm depends on the capabilities of the card (could also be `ES256`)

#### Payload:
```json
{
 "exp":"1479621923",
 "iat":"1479621900",
 "aud":"https://example.com/",
 "iss":"TBS",
 "sub":"EE:38207162722",
 "nonce":"NONCEVALUE",
 "jti":"Upr5dVwBrbuXotFqQxQ8WwUORIOkydG9kpEQ1gfEsDc"
}
```
* Remark about `"iss"`: TBS, `http://self-issued.me` for OpenID compatibility?
* Remark about `"sub"`: TBS, the value is informative, actual vetted identity is signed by certificate issuer.
* Remark about `"jti"`: TBS, used or not, vs nonce
* Remark about `"nonce"`: TBS

## User-Agent requirements
* Implementations SHOULD follow CCA UX:
  * asking for permission before sending authentication
  * keeping a mapping of "remembered sites"

## Reading materials:
* http://www.browserauth.net/
* OpenID Connect core spec
  * http://openid.net/specs/openid-connect-core-1_0.html#IDToken
  * http://openid.net/specs/openid-connect-core-1_0.html#SelfIssued
* http://webpki.org/papers/PKI/webauth.pdf
* [RFC 7519](https://tools.ietf.org/html/rfc7519)
* [RFC 7800](https://tools.ietf.org/html/rfc7800)
* https://www.w3.org/2012/webcrypto/webcrypto-next-workshop/papers/webcrypto2014_submission_8.pdf
* https://firebase.google.com/docs/auth/admin/verify-id-tokens
