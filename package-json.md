# package.json

The fields serve different purposes:

- `packageManager`: Corepack and mise select npm version.
- `devEngines.packageManager`: npm rejects commands when the active npm version is wrong.
- `devEngines.runtime`: npm rejects commands when the active node version is wrong.

So both are needed for selection plus enforcement.

mise also reads `devEngines` to select the pinned Node/npm version.
