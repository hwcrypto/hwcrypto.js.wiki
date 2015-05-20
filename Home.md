# EID-WEB-TF
> Task Force for smart card based eID usage on the Web with Desktop and Mobile devices.

Contact point: Martin Paljak martin.paljak@ria.ee

Target: a [polyfill](https://remysharp.com/2010/10/08/what-is-a-polyfill) for PKI smart card access in modern user agents (in addition to TSL Client Certificate Authentication) for daily operations which are not in scope for WebCryptoAPI: ([signing](http://www.w3.org/2012/webcrypto/wiki/Use_Cases#Signing_data_using_a_smart_card), [authentication](http://www.w3.org/2012/webcrypto/wiki/Use_Cases#Signing_an_authentication_challenge) etc). This means a modern, asynchronous ([Promises](http://www.html5rocks.com/en/tutorials/es6/promises/)) API with sufficiently generic yet applicable approach. Relates to [WebCryptoAPI](http://www.w3.org/TR/WebCryptoAPI/) and [WebCrypto.Next](http://www.w3.org/2012/webcrypto/webcrypto-next-workshop/) but is meant for use with existing credentials and existing browsers and due to the nature of centrally issued credentials, ignoring [SOP (Same Origin Policy)](https://www.w3.org/Security/wiki/Same_Origin_Policy). Only use of pre-issued credentials, no provisioning like with [&lt;keygen&gt;](http://www.w3.org/TR/html-markup/keygen.html). The abstraction level exposed to application developer is WebCrytoAPI layer, not [APDU](http://en.wikipedia.org/wiki/Smart_card_application_protocol_data_unit) layer.


## Deliverable 1 - [[JavaScript API|ModernAPI]]
- as supposed to be used by application developers
- described with [WebIDL](http://www.w3.org/TR/WebIDL)
- borrow from WebCryptoAPI to be "similar in spirit"
- borrow from [webcrypto-keydiscovery](https://dvcs.w3.org/hg/webcrypto-keydiscovery/raw-file/tip/Overview.html)
- communicate to http://html5apps-project.eu/standards-coordination/

## Deliverable 2 - Reference implementation
- [[hwcrypto.js]] providing the polyfill for a bunch of existing implementations:
  - Browser plugins with [[LegacyAPI]]
    - NPAPI (browser-token-signing)
    - IE BHO
    - Google Native Messaging (chrome-token-signing)
  - localhost services
    - [SCS](http://www.omatpysakit.fi/tester/) ([Specification PDF](http://www.omatpysakit.fi/tester/HTML5-and-Digital-Signatures-2014-10-13.pdf)) from Finland
    - German [TR-03124](https://www.bsi.bund.de/DE/Publikationen/TechnischeRichtlinien/tr03124/index_htm.html) ?
  - Other plugins (POC)
    - [[SignWiseAPI]] (application/x-signwiseplugin and Chrome extension)
    - Morpho plugin https://chrome.google.com/webstore/detail/morpho-smartcard-access/eanapcfllikglcmjjboogimjjodcakgp
    - Gemalto Sconnect https://chrome.google.com/webstore/detail/sconnect/mjhbkkaddmmnkghdnnmkjcgpphnopnfk
    - Firebreath 2 http://www.firebreath.org/display/documentation/FireBreath+2.0%3A+Browser+Plugins+in+a+post-NPAPI+world
  - APDU interfaces (POC)
    - [WebCard](https://github.com/cardid/WebCard) (application/x-webcard)?

The purpose is to demonstrate the feasibility of a single unified API via different "browser-penetration" components.

## Deliverable 3 - Sample application
- [`sign.html`](https://open-eid.github.io/hwcrypto.js/sign.html) ([source](https://github.com/open-eid/hwcrypto.js/blob/gh-pages/sign.html)) which demonstrates successful "give signature" operation with at least
  - Cards
    - Estonian eID
    - Finnish eID
      - probably also: Latvian, Lithuanian, Belgian, Spanish, Portuguese
  - Platforms
    - Windows (7, 8)
    - OSX (10.9, 10.10)
    - Linux (Ubuntu latest/LTS, Fedora latest)
    - Android (KitKat, Lollipop)
  - Browsers
    - Firefox
    - Chrome
    - IE
    - Safari
  - Technology bridges
    - NPAPI ([[LegacyAPI]] and possibly [[SignWiseAPI]])
    - Chrome Native Messaging ([[LegacyAPI]] and possibly [[SignWiseAPI]])
    - SCS

## On-host components
- Some "native" code needs to be present on the host platform for talking to the hardware, be it a browser plugin or local web service or browser itself or something else. The implementation details are left to component developers but generic implementation suggestions are given and the adapter framework described. The purpose of the API is to provide for "portable web code".
- Essentially all the relevant on-host components have a "NAT-traversal" nature, meaning that they enable to connect endpoints (web applications and pre-issued keys on a smart card) which browser vendors would not like to allow.
- The de facto standard for extending browser capabilities has been [NPAPI](http://en.wikipedia.org/wiki/NPAPI) which is showing its age and is being actively abandoned by browser vendors (together with other relicts like Java applets). 

## Background reading:
- http://polycrypt.net/
- http://www.firebreath.org/display/documentation/Browser+Plugins+in+a+post-NPAPI+world
- http://www.chromium.org/developers/npapi-deprecation
- proposal for WebCrypto from Microsoft - https://www.w3.org/2012/webcrypto/wiki/images/d/dd/CertAndKey_Management_Requirements_for_WebCrypto_microsoft.pdf
- another sensible proposal for signatures on the web - http://www.w3.org/2012/webcrypto/webcrypto-next-workshop/papers/Using_the_W3C_WebCrypto_API_for_Document_Signing.html
- OASIS DSS - http://docs.oasis-open.org/dss-x/localsig/v1.0/csprd02/localsig-v1.0-csprd02.html
  - 1.7.3.1 Introduction of a User Agent unfortunately states that: This profile does not specify how the User Agent obtains the digital signature value: it is left to the implementers.
- What it is all about - connecting to native in a better way than NPAPI: https://cyberphone.github.io/openkeystore/resources/docs/web2native-bridge.pdf