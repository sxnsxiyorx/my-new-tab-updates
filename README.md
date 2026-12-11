# My New Tab — updates

Firefox reads `updates.json` from this repo to update the My New Tab add-on.
The add-on's `manifest.json` points at it with
`browser_specific_settings.gecko.update_url`.

## Releasing a new version

1. Raise `version` in the add-on's `manifest.json` and submit the zip on
   addons.mozilla.org (self-distribution, "On your own").
2. When Mozilla has signed it, download the signed `.xpi`.
3. Here, create a release tagged `v<version>` and attach the `.xpi` named
   `my-new-tab-<version>.xpi`.
4. Add an entry for the version to `updates.json` and push.
