# Known issues as of v0.0.3-review
This is a list of incompatibilities of the user-facing API. For a list of issues with plugin [[CurrentAPI]]
- None of the plugins signals `"no_certificates"` but incorrectly `"user_cancel"`
- IE BHO filters incoming hashes (does not support SHA384 for example) but signals generic error 4 which translates to `"technical_error"`
- Current chrome-token-signing (Linux) is not usable