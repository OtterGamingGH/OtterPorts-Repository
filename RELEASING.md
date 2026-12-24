# Publishing and updating ports

This repository uses a single rolling GitHub release tagged `downloads`. Each port is independently versioned in `ports/<port-slug>/`.

## First-time setup

Create the `downloads` release once. Use a short title such as **OtterPorts Downloads**. Publish only validated, redistributable port files; keep original game data and proprietary dependencies outside the release. All asset basenames must be unique across ports.

## Update just one port

1. Build and verify that port; keep a local backup of the previous downloads.
2. Update only its changelog, version and checksums under `ports/<port-slug>/`.
3. Upload only its changed assets to the existing release, keeping their names stable. With an authenticated GitHub CLI:

   ```sh
   gh release upload downloads Deltatraveler-Vita-Preview.vpk Deltatraveler-Radical-WIP-Source.zip --clobber --repo OtterGamingGH/OtterPorts-Repository
   ```

   Replace the example filenames with the specific port's validated assets. Do not remove or re-upload other ports' files. For safety keep the prior build until the new asset downloads and hash verification succeed. GitHub's replacement operation removes the existing asset before uploading a new one, so avoid simultaneous updates to the same asset.
4. Verify the files and checksum. The stable link pattern is `https://github.com/OtterGamingGH/OtterPorts-Repository/releases/download/downloads/<asset-filename>`.

Use the port-specific changelog and manifest for version history, not the global release title. A new release is not required for routine updates. If separate historical release snapshots are ever wanted, use tags such as `deltatraveler/v0.1.0` without changing the rolling link.

## Add a future port

Create `ports/<port-slug>/README.md`, `CHANGELOG.md` and `manifest.json`; add one row to the main README and upload namespaced assets to the same rolling release. Existing ports are not affected.
