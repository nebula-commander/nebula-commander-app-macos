# Nebula Commander for macOS

Placeholder. The native macOS app (SwiftUI, menu bar) is planned but not started.

It will be a front end for the `ncclient` service (`nebula-commander-service`, whose
`ncclient/macos/` package is also a placeholder) and will follow the shared design spec and
contract in `nebula-commander-app-shared`, like the Windows and Linux apps.

Until then, macOS devices run the `ncclient` CLI under launchd; see `examples/` in
`nebula-commander-service`.
