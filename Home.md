# EID-WEB-TF
> Task Force for smart card based eID usage on the Web with Desktop and Mobile devices.

Target: a [polyfill](https://remysharp.com/2010/10/08/what-is-a-polyfill) for smart card access in modern browsers for PKI operations (signing, authentication etc). This means a modern, asynchronous ([Promises](http://www.html5rocks.com/en/tutorials/es6/promises/)) API with sufficiently generic yet applicable approach. Relates to [WebCryptoAPI](http://www.w3.org/TR/WebCryptoAPI/) and [WebCrypto.Next](http://www.w3.org/2012/webcrypto/webcrypto-next-workshop/) but is meant for use with existing credentials and existing browsers and due to the nature of centrally issued credentials, ignoring [SOP (Same Origin Policy)](https://www.w3.org/Security/wiki/Same_Origin_Policy). Only use of pre-issued credentials, no provisioning like with [<keygen>](http://www.w3.org/TR/html-markup/keygen.html).


## Deliverable 1 - JavaScript API
- as supposed to be used by application developers
- http://www.w3.org/TR/WebIDL ?
- probably borrow some from WebCryptoAPI to be "similar in spirit"

## Deliverable 2 - Reference implementation
- A library providing the polyfill for a bunch of existing methods:
- NPAPI
- Google Native Client

## On-host components
- Some "native" code needs to be present on the host platform for talking to the hardware, be it a browser plugin, local web service etc. The implementation details are left to developers but generic implementation suggestions are given and the adapter framework described. The purpose of the API is to provide for "portable code".


* Mozilla/Firefox
 - NPAPI
* Microsoft/IE
 - TBD
* Google/Chrome
 - NPAPI death
 - NaCl - 
* Apple/Safari
 - TBD