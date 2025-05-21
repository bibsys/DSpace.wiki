## Release notes:

* Fix attestation header image: The header image isn't included into the generated author attestation.
* Fix attestation heandle link: Handle link is only generated when a publication is validated for public archive. So when the publication is still in validation, there is no handle links with it. Handle link cannot be included into the attestation because it doesn't yet exist at this time --> remove it from author attestation
* Faculty facet: Show all faculties into the faculty facet. This solves the issue into the home page faculty widget (bibsys/DSpace#181)
* Administrator can manage any workflow (aka validation) items whatever its researcher profile params

## What to do:
* Run new ANT step during image build process: Update the `Dockerfile` to include new `copy_assets` step. Check `https://github.com/bibsys/DSpace/pull/183/commits/b694840e76bfa409d2e67cc9cf3518d7798f284d#diff-dd2c0eb6ea5cfc6c4bd4eac30934e2d5746747af48fef6da689e85b752f39557`  