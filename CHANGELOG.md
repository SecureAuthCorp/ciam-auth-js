## [2.0.10] - 2026-12-14
### Fixed
- The bundle no longer calls `new Function`, so it loads without errors or CSP violation reports under a Content Security Policy that omits `'unsafe-eval'`

## [2.0.9] - 2025-09-12
### Added
- `debug` query param support in authorize

## [2.0.7] - 2025-05-19
### Added
- Token exchange method
- Flag to disable library automatically setting access token, allowing client app more fine-grained control
- idp_hint, login_hint support in authorize
- Dynamic redirect URI support
- acr_values support in authorize
- authentication_code support in authorize
- store client_id in state
- add stopSilentAuthentication method

### Changed
- silentAuthentication method not accepting 'timeout ratio factor' number as the argument anymore, but a configuration object with the following properties:
  - `timeoutRatioFactor` (number) - must be a number greater than `0` and less than `1` (default: `0.75`)
  - `runImmediately` (boolean) - if set to `true`, the method will run immediately without waiting for the timeout (default: `false`)

### Fixed
- Silent authentication doesn't give up after first fail
- The "Unicode Problem" with 16-bit-encoded strings

## [1.0.0] - 2020-12-02
### Changed
- Refactor to use Cloudentity ACP and PKCE as default authorization method

## [0.10.0] - 2019-04-12
### Added
- initial client (basic OAuth implicit flow support) - WIP
- basic options validation
- basic documentation - WIP
- build config
- configurable 'authorizationUri' and 'userInfoUri' when this urls needs to by customized, 'domain' options has some predefined values provided e.g. protocol, pathnames
- nonce support

## [Project init]
### Added
- initial project files
- EULA
