# Electron setup compatibility

Electron no longer needs a separate MAP Lab augmentation.

- Application setup and Electron Kit integration: `fm read extensions/electron/README.md --store mp-lb/fssstack` and `fm read extensions/electron/integration.md --store mp-lb/fssstack`.
- Signing, release workflows, installer distribution and feeds: `fm read desktop-releases.md --store mp-lb/arcnet`.

ArcNet’s desktop capability is available before Electron is installed. The standard workflow is installed during ArcNet setup, skips when no Electron app exists, and discovers apps added later, releasing them on every push to `main`. Signing credentials are required only for actual releases. Preserve existing custom release policies.
