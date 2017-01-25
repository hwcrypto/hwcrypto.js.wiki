![Render](https://www.websequencediagrams.com/cgi-bin/cdraw?lz=IyBCcm93c2VyIFNpZ25pbmcgV2l0aCBod2NyeXB0by5qcwojIFNvdXJjZSBjb2RlIG9mIHRoZSBzZXF1ZW5jZSBkaWFncmFtCiMgTWFkZSB3aXRoIGZyZWUgd2VidG9vbDogaHR0cHM6Ly93d3cud2ViADIIADIHcy5jb20vCiMgCiMgRABGBiBjYW4gYmUgdmlld2VkIGJ5IGNvcHlpbmcgdGhpcyBmaWxlIGludG8ANSUgZGlhbG9nLgojIEl0J3MgYWxzbyBwb3NzaWJsZSB0byBkb3dubG9hZCBQTkcAVgZmcm9tAIEOKChhbmQAQg11cABIBQCBGwUAgSoFcmVwb3NpdG9yeSkKIwp0aXRsZQCCUiIKbm90ZSBsZWZ0IG9mIFdlYkFwcDoKICBDb21wb3NlIGFuZCBkaXNwbGF5CiAgd2ViIHBhZ2Ugd2hlcmUgdGhlCiAgYgCDUQdzAINRB21vZHVsZQogAINQDCBpcyBsb2FkZWQKZW5kIG5vdGUKCgBoBi0-AIN5CzogY2FsbCBnZXRDZXJ0aWZpY2F0ZSgpCgoAhB0LLT4AhEIIcGx1Z2luL2V4dGVuc2lvbjoKCgADGC0-AIRvCHRva2VuOgCBcgdyaWdoAIF1BQAPDyAgUmVhZACBeQVyZXR1cm4AgVYICiAgYwCBEAoAgzwGAIFxCABVBQogIGNvbm5lY3RlZCAAgxYFZSB1c2VyJ3MAFQVtcHV0ZXIAgXoLAIEKDQCBPxwAgUAaAII0DACCGw8Ag0oHUgCBOgplcidzAIE3DACDaBpyZWF0ZSBCRE9DIGNvbnRhaW5lciwgcHJlcGFyZQogAINrBWF0dXJlIFhNTCBzdHJ1YwAJBWFuZCAKICBjYWxjdWxhdACEIgUgaGFzaCB0aGF0IGlzAIECBmQKICAoZS5nLiB1c2UgRGlnaWRvY1NlcnZpYwCHTwUgcwAGBgogIG9yABsFRG9jIGxpYnJhcmllcykAhD4LAIUaKgCFOQkKIACIPAYAhScWIGFuZAogIGhhcyB0b2kgYmUAgSsIAIUZJHNpZ24AhD51U2VuZACCYgtvAIUIEQCCaQZzbWFydGNhcmQpAIVUDACHRgYAg0oKdmFsdWUAhDhwUwBwDwCIfiB0aGUgZmluYWwAhSIFCiAgZG9jdW1lbnQgYnkgYWRkAItFBmUgUlNBAIFLEgCHFggAhT8JCiAAhTsPAIUHGACKAwcAhRoHAIUAHw&s=vs2010)

## Source (to be manually updated)
```
# Browser Signing With hwcrypto.js
# Source code of the sequence diagram
# Made with free webtool: https://www.websequencediagrams.com/
# 
# Diagram can be viewed by copying this file into https://www.websequencediagrams.com/ dialog.
# It's also possible to download PNG file from https://www.websequencediagrams.com/
# (and possible to upload into this repository)
#
title Browser Signing With hwcrypto.js

note left of WebApp:
  Compose and display
  web page where the
  browser signing module
  hwcrypto.js is loaded
end note

WebApp->hwcrypto.js: call getCertificate()

hwcrypto.js->Browser plugin/extension:

Browser plugin/extension->Signing token:

note right of Signing token:
  Read and return signing
  certificate from signing token
  connected to the user's
  computer
end note

Signing token->Browser plugin/extension:
Browser plugin/extension->hwcrypto.js:

hwcrypto.js->WebApp:Return signer's certificate

note left of WebApp:
  Create BDOC container, prepare
  signature XML structure and 
  calculate the hash that is signed
  (e.g. use DigidocService web service
  or DigiDoc libraries)
end note

note left of WebApp:
  Compose and display web page
  with browser signing module and
  has toi be signed
end note

WebApp->hwcrypto.js: call sign()

hwcrypto.js->Browser plugin/extension:

Browser plugin/extension->Signing token:

note right of Signing token:
  Send the hash to signing token
  (e.g. smartcard) and return the
  signature value
end note

Signing token->Browser plugin/extension:
Browser plugin/extension->hwcrypto.js:

hwcrypto.js->WebApp:Signature value

note left of WebApp:
  Compose the final BDOC
  document by adding the RSA
  signature value to the signature
  XML structure (e.g. use DigidocService
  web service or DigiDoc libraries)
end note
```