# Hermes desktop integration

This public Stow package contains only generic service definitions and a sync wrapper. Never add live Hermes configuration, credentials, memories or private skills here. Keep those in the local Hermes home and use the existing private sanitized backup. Dotfiles sync skips dirty trees and never stages or pushes files automatically. Review and push dotfiles manually. Install with GNU Stow after backing up conflicting units, then reload systemd and enable the timer. The existing backup script must target desktop.
