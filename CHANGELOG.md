# Change Log

## 5.1.0

- Add support for Collection2 5 with SimpleSchema 3. Existing Collection2 4 and SimpleSchema 1 and 2 dependency ranges remain available.
- Skip schemas without SimpleSchema’s `addValidator` API so other Collection2 adapters can coexist in the same app. Deny rules apply only to SimpleSchema fields.
- Test allowed and rejected async writes on the server and in the browser, including upserts with and without a matching document.

Collection2 5 requires Meteor 3.1.2+ and the async write methods `insertAsync`, `updateAsync`, and `upsertAsync`. Apps using Collection2 4 can keep their existing Meteor version.

## 5.0.0

- Load Collection2 statically so the schema attachment listener is ready when application code runs.
- Update the test app for Meteor 2 and 3.

## 4.0.2

Updated dependencies for `aldeed:collection2@4.0.4`

Added compatibility for `aldeed:simple-schema@2.0.0`

Api versions from now include Meteor `3.0.1` and `3.1`

## 4.0.1

Updated to depend on `aldeed:collection2@4.0.1`

Updated to be compatible with Meteor 3.0-rc.0

## 4.0.0

Update to depend on `aldeed:collection2@4.0.0`

Switched back to using `aldeed:simple-schema` instead of the NPM version as per `collection2@4.0.0` requirements.

Minimum Meteor version is `2.8.1` and added compatibility for Meteor 3.

## 3.1.0

Update to depend on `aldeed:collection2@3.5.0`. Add the appropriate Meteor version constraints, starting lowest with Meteor v1.12.1.

Update testing dependencies

## 3.0.0

Updated to depend on `aldeed:collection2@3.0.0` rather than `aldeed:collection2-core`. Core has been merged back into the main package as a 3.0.0 release.

## 2.0.1

Fix default error messages

## 2.0.0

For use with aldeed:collection2-core@2.0.0. Requires SimpleSchema 2.0

## 1.1.0

Support for SimpleSchema 2.0

## 1.0.0

Initial release. Originally included in the aldeed:collection2 package.
