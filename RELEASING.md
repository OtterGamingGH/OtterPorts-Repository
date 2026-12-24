# Publishing and updating ports

Each port has its own GitHub releases in this repository. Every version gets a distinct namespaced tag, e.g. `deltatraveler/v0.8`, `deltatraveler/v0.9`, or `another-port/v1.0`. Use release titles such as **DELTATRAVELER — PS Vita v0.8 (beta)**. Version tags never move, and published assets are never overwritten.

## Update just one port

1. Build and verify the exact VPK, matching source and any redistributable companions for that port. Keep original game data and proprietary dependencies outside public releases.
2. Update the port changelog with changes and test scope; prepare the new version and SHA-256 manifest. Use an unused version tag and namespaced, versioned asset filenames.
3. Create a draft release using the new tag, targeting the reviewed commit. Upload the VPK, source archive and the compatible port-specific patcher(s) and patcher source, even if those patchers did not change. Link shared reusable tools to their existing release. Example using an authenticated GitHub CLI:

   ```sh
   gh release create deltatraveler/v0.9 \
     Deltatraveler-PSVita-v0.9.vpk \
     Deltatraveler-PSVita-v0.9-Source.zip \
     --repo OtterGamingGH/OtterPorts-Repository \
     --target main \
     --title "DELTATRAVELER — PS Vita v0.9 (beta)" \
     --notes-file release-notes.md --draft --prerelease
   ```

4. Verify the draft title, tag, asset names and SHA-256 digests, then publish it. Label beta builds as pre-releases. Never use `--clobber` or delete an earlier release as part of a routine update.
5. Update only that port's `README.md`, `CHANGELOG.md` and `manifest.json`, and its current-release row in the main README. Point all current links to the newly published release and verify publication. Other ports remain untouched.

GitHub's repository-wide Latest link does not distinguish ports. The repository README and each port's manifest are the canonical per-port latest-version pointers. Individual version URLs remain permanent, e.g. `https://github.com/OtterGamingGH/OtterPorts-Repository/releases/tag/deltatraveler%2Fv0.8`.

## Add a future port

Create `ports/<port-slug>/README.md`, `CHANGELOG.md` and `manifest.json`; add one row to the main README and create the first versioned release using the same workflow. No older ports need to be added or updated.

## Existing downloads

The previous `downloads` release remains available to preserve old links and host legacy copies of the native data patcher 1.1 and the shared OtterUI toolkit. New port updates use separate releases instead of adding to it.
