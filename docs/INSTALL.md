# Installation

## Download one file

Open any independent demo from the gallery, then click **Download one-file source**. Add the file beside your HTML and register it with a module script:

```html
<script type="module" src="./bloom-clover-toggle.js"></script>
<bloom-clover-toggle name="enabled"></bloom-clover-toggle>
```

No runtime package, font, image service or CDN is required. Use a local HTTP server for module loading if testing locally.

## GitHub Packages

Configure the scope in your user-level npm configuration. Never commit a credential.

```ini
@brajesh31-dev:registry=https://npm.pkg.github.com
```

Once registry verification completes, use `npm install @brajesh31-dev/bloom-clover-toggle` for one component or `npm install @brajesh31-dev/bloom-chamber-controls` for all 71. Every component has an independent name listed in [COMMANDS.md](COMMANDS.md). Authenticate with GitHub Packages according to your account's permissions.

The release also provides individual and umbrella `.tgz` archives and SHA256SUMS via GitHub Releases. Verify the checksums before installing an archive. No public npmjs staging is part of this release.
