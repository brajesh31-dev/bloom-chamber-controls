# Release and verification

Version 0.1.0 targets 71 independent ES modules and one umbrella archive. No third-party runtime dependencies, external artwork, remote file uploads, or music are bundled.

1. Run `npm run check` for static source, catalog, package and zero-runtime-import checks.
2. Run the browser workflow for all six viewport/motion combinations: 930, 390 and 320 CSS px with normal and reduced motion. Every individual route is exercised, including native form submission and reset.
3. Build the immutable candidate archives via `node scripts/pack-local.mjs /tmp/bloom-release`; verify real local installation via `node scripts/verify-install.mjs /tmp/bloom-release`.
4. Verify `SHA256SUMS`, then publish 71 individual archives and one umbrella archive as a single immutable GitHub release.
5. Publish exactly those archives to GitHub Packages and check each registry version's SHA-512 integrity. Public npmjs publication is not part of this release.
6. Verify the Pages deployment from Actions and inspect hosted interactions, especially keyboard/reverse motion.

No archive is a published artifact until its release and registry verification finish. Existing mismatched versions must not be replaced. A transient post-publication registry read can be retried with bounded backoff without republishing.
