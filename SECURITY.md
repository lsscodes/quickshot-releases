# Security policy

## Reporting a vulnerability

Please use GitHub private vulnerability reporting: open this repository's **Security** tab, choose
**Report a vulnerability** and describe the problem (version, platform, steps to reproduce). Only the
maintainer can see the report. Please do not open a public issue for a security problem.

You can expect an acknowledgement within a few days. Fixes ship as a new release; the release notes say
when a change is security related.

## Supported versions

Only the latest release receives security fixes. Use "Check for updates" in the tray menu or
`quickshot check-update` to see whether you are current.

## Verifying downloads

Each release includes a `SHA256SUMS` file. Download it together with the files you want, then in the same
folder run:

```sh
sha256sum -c SHA256SUMS --ignore-missing       # Linux
shasum -a 256 -c SHA256SUMS --ignore-missing   # macOS
```

Every file you downloaded must report `OK`. On Windows, compare `(Get-FileHash <file>).Hash` with the
matching line of `SHA256SUMS`. Download only from this repository's Releases page.

The checksums are published beside the files, so they detect a corrupted or substituted download but cannot
protect against someone who has write access to this repository. Releases are not signed.
