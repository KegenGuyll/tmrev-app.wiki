# Deploying a new version of Tmrev

## Generating a new version tag in `Github`
Try your best to follow the semantic versioning rules and have copiolt generate a summary of all pull request for this specific build version.

## Updating build versions for deployment

### `app.config.js`
This file controls the configuration for `expo builds`, which is only used for Android. IOS builds are handled separately by `xCode Cloud`

#### What must be updated
- `version` needs to match the version tag in `Github`
- `android.versionCode` needs to be incremented by one

### `Info.plist`
This file controls the configuration for IOS builds in `xCode Cloud`

### What must be updated
- `CFBundleShortVersionString` needs to match the version tag in `Github`

### `package.json`
This files doesn't necessarily need to be updated but for consistency sake update this file as well

- `version` needs to match the version tag in `Github`
