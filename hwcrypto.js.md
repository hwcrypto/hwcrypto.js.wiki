# Requirements
- Non-functional:
 - [semantic versioning](http://semver.org/)
 - http://www.w3.org/2001/tag/doc/promises-guide
 - distributed as formatted&linted human readable
 - distributed as minified JS (plain and with IE fixes ;))
 - MIT license
- Automatic "best" backend selection:
 - chrome-extension (asynchronous)
 - npapi-plugin
 - SCS
- Manual backend selection 

# Development
- Requirements:
  - nodejs
  - npm (`npm install -g npm`)
- Check out the source: `git clone https://github.com/open-eid/js-token-signing`
- Install dependencies: `npm install` plus `bower install`
- Test and build: `grunt`
- When releasing a new version:
  - follow semantic versioning
  - change the version in `package.json`, commit, tag and push to Github
  - run `make publish`







# Dependencies
- `Promise`
  - [Can I use](http://caniuse.com/#feat=promises)
  - [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
    - [Polyfill1](https://github.com/getify/native-promise-only)
    - [Polyfill2](https://github.com/jakearchibald/es6-promise)
- `Uint8Array`
 - [Can I use](http://caniuse.com/#feat=typedarrays)
 - [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array)
- WebCrypto recommended
 - [Can I use](http://caniuse.com/#feat=cryptography)
 - [MDN](https://developer.mozilla.org/en-US/docs/Web/API/Crypto)


