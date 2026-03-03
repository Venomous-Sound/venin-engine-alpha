# venin-engine-alpha
Private release artifacts for Venin Engine beta installers (macOS/Windows), distributed via Discord magic links and validated in-app.

# Venin Engine Releases

This repository stores Venin Engine installer artifacts and release notes for beta distribution.

## Purpose

- Publish macOS (`.dmg`) and Windows (`.exe`) installer builds
- Keep release history and version notes
- Provide stable URLs for auth API redirect targets

## Distribution Flow

1. User runs `/beta join` in Discord.
2. ChefBot requests a signed magic link from `venin-auth-api`.
3. User opens `.../dl/<token>`.
4. Auth API redirects to installer URL configured in runtime env:
   - `MAC_INSTALLER_URL`
   - `WINDOWS_INSTALLER_URL`

## Security Model (Current)

- Shared secret secures bot -> auth API link minting.
- Installer links can still be redistributed.
- Real access control is enforced in-app via activation/license checks.

## Release Checklist

1. Upload new `.dmg` and `.exe` artifacts.
2. Create release notes with version + changelog.
3. Update auth API runtime env on server:
   - `MAC_INSTALLER_URL=<new-url>`
   - `WINDOWS_INSTALLER_URL=<new-url>`
4. Restart auth API.
5. Run smoke test and `/beta join` verification.

## Canonical Web

Official site: `https://www.venomous-sound.com`

Copyright (c) 2026 Venomous Sound. All rights reserved.

This repository and all contents are proprietary and confidential.
No permission is granted to use, copy, modify, distribute, sublicense, or create derivative works
without prior written permission from Venomous Sound.
