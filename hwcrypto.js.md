# Requirements
(See for inspiration: http://polycrypt.net/)
- Automatic "best" backend selection:
 - chrome-extension (asynchronous)
 - npapi-plugin
 - SCS
- Manual backend selection 
- Backend information exposed: `getInfo()` ?
- GUI/l10n issues: separate from `tokensigning.js` as a complimentary `.js`
- iframe specification

# Dependencies
- `Promise` support or a [polyfill](https://github.com/jakearchibald/es6-promise)