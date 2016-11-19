For various reasons (poor UX, resistance from browser vendors, lack of support on mobile platforms, server configuration requirements etc) using TLS CCA (Client Certificate Authentication) for end-user authentication with eID smart cards is not feasible in the long run, even if this type of session establishment has desirable security properties (like implicit MITM protection).

Current alternative efforts that have potential horizontal reach, seem to focus around IdP-s (3rd party service providers), XML based schemes (SAML2, ISO 24727 etc), low level "PKCS#11 style API-s" or require an all-in commitment to a very different scheme like FIDO. Initiatives like WebCryptoAPI this far have failed to deliver, no support for existing infrastructure is planned.

Having simple, web-scale implementations these days usually means omitting overly complex architectures and XML in favour of JSON and one of the requirements for a fail-safe solution is to be able to function without a dependence on an on-line third party.

Thus it seems sensible to define an authentication scheme that relies on client-side capability of providing JWT tokens with authentication information to websites, and to define requirements for client and server side implementations.

Much like the situation with online signature schemes is a messy, fragmented zoo (retired Java applets, ActiveX components, NPAPI plugins, native messaging extensions, localhost services etc, all with different interfaces on different platforms) there do exist implementations right now that implement some sort of authentication capabilities as well, but there is no visible standardization effort.

This does make the server-side a bit more complex, but also more transparent, as the authentication step is also more explicit than with TLS, which is often implemented implicitly in an off-load appliance and not in the application itself.

The outcomes of this effort will be:
* JS API/library exposed to websites (much like hwcrypto.js)
* JWT family based token specification
* reference implementation in "*-token-signing" extension/plugin platform.

## Reading materials:
* http://www.browserauth.net/
* http://openid.net/specs/openid-connect-core-1_0.html#IDToken
* [RFC 7519](https://tools.ietf.org/html/rfc7519)
* [RFC 7800](https://tools.ietf.org/html/rfc7800)
* https://www.w3.org/2012/webcrypto/webcrypto-next-workshop/papers/webcrypto2014_submission_8.pdf



 