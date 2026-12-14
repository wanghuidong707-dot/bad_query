# iWidget Shake build

This branch builds a modified iWidget based on the public GPL-3.0 project
[Littleor/iWidget](https://github.com/Littleor/iWidget), pinned to commit
`2f7c03ab1df16f2bd5e37425af42d71909056341`.

The patch adds a foreground-only shake gesture that opens a clearly labelled,
read-only device-information sheet. It does not embed Mond, perform sandbox
escapes, modify MobileGestalt, or grant additional system privileges.

## Build

GitHub Actions builds an **unsigned** iOS device IPA on a macOS runner.
Unsigned IPA files are not directly installable; they must be signed with a
valid development/distribution identity and matching provisioning profile.

Run the workflow from the Actions tab: **Build iWidget Shake unsigned IPA**.
