# 7zip-action-test
Test repository for [sefinek/7zip-action](https://github.com/sefinek/7zip-action). It uses the action from the `main` branch.

- **Test** packs the photos on Linux, Windows and macOS, unpacks them and compares them with the originals. Runs after every push to `main` or manually.
- **Release** creates a real release with the packed photos. Runs after a `v*` tag is pushed or manually, by default as a draft.

To show your account as the author of the releases, add a personal access token as the `RELEASE_TOKEN` secret.
