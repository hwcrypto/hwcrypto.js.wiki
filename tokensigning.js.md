# Requirements
(See for inspiration: http://polycrypt.net/)

- Asynchronous API
- If the NPAPI plugin and Chrome extension are installed simultaneously then the extension is loaded and used. 
- If the extension is not found/cannot be loaded then tokensinging.js tries to load alternative signing module (e.g. NPAPI).
- Possibility to acquire data for statistics/logging (type/version of signing module, tokensigning.js version, etc). 
- Support for iframes?
- Error handling and error messages - translating/rephrasing signing module's error messages? Different languages?