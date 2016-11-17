For various reasons (poor UX, resistance from browser vendors, lack of support on mobile platforms, server configuration requirements etc) using TLS CCA (Client Certificate Authentication) for end-user authentication with eID smart cards is not feasible in the long run, even if this type of session establishment has desirable security properties (like implicit MITM protection).

Current alternative efforts that have potential horizontal reach, seem to focus around IdP-s (3rd party service providers), XML based schemes (SAML2, ISO 24727 etc), low level "PKCS#11 style API-s" or require an all-in commitment to a very different scheme like FIDO.

Having simple, web-scale implementations these days usually means omitting overly complex architectures and XML in favour of JSON and one of the requirements for a fail-safe solution is to be able to function without a dependence on an on-line third party.

Thus it seems sensible to define an authentication scheme that relies on client-side capability of providing JWT tokens with authentication information to websites, and to define requirements for client and server side implementations.

## Reading materials:
* [RFC 7519](https://tools.ietf.org/html/rfc7519)
* [RFC 7800](https://tools.ietf.org/html/rfc7800)
* https://www.w3.org/2012/webcrypto/webcrypto-next-workshop/papers/webcrypto2014_submission_8.pdf
* http://www.browserauth.net/



 