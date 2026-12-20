# 1password

Unique features:

- remembers how you signed into sites using SSO rather than password
- unlock vault via TouchId on Mac
- can share vault items via a link with folks who don't have 1password
- can input password into desktop apps
- uses a secret key + password to lock vault - means password key logging is insufficient
- supports passkeys across browsers and devices

## Private keys

The 1password desktop app will return private keys in OpenSSH format.

But the `op` cli returns them in RSA format (ie: PKCS #8).

See [this discussion](https://1password.community/discussion/comment/672965/#Comment_6729655).

## Usage

Read private key in PKCS #8 format:

```
op read op://Personal/awesome.private-key/'Private Key'
```

Set github secrets:

```
op read op://Personal/my-gh-app.appid/notesPlain | gh secret set APP_ID
op read op://Personal/my-gh-app.private-key/'Private Key' | gh secret set APP_PRIVATE_KEY
```

## Connecting to other Browsers

`Settings -> Browser -> Add Browser` this allows browsers that have the extension installed to access the 1password native app. Without this, the browser extension can still access the vault but it needs to do an unlock itself.

## No accounts configured for use with 1Password CLI

You need to grant your terminal access to data from other apps ie: `SystemPolicyAppData`

See [If you see “No accounts configured” on macOS 27 Golden Gate](https://www.1password.dev/cli/app-integration#if-you-see-%E2%80%9Cno-accounts-configured%E2%80%9D-on-macos-27-golden-gate).

This can be reset using `tccutil reset SystemPolicyAppData $CFBundleIdentifier`
