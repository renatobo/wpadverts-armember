# WP Adverts <> ARMember

![WP Adverts <> ARMember](assets/wpadverts-armember-settings-banner.svg)

[![WordPress](https://img.shields.io/badge/WordPress-7.2%2B-21759B?logo=wordpress&logoColor=white)](https://wordpress.org/)
[![PHP](https://img.shields.io/badge/PHP-8.4%2B-777bb4?logo=php&logoColor=white)](https://www.php.net/)
[![Tested up to](https://img.shields.io/badge/Tested%20up%20to-7.2-21759B?logo=wordpress&logoColor=white)](https://wordpress.org/)
[![Release](https://img.shields.io/github/v/release/renatobo/wpadverts-armember?label=release)](https://github.com/renatobo/wpadverts-armember/releases)
[![License: GPL v2 or later](https://img.shields.io/badge/License-GPL%20v2%20or%20later-blue.svg)](https://www.gnu.org/licenses/gpl-2.0.html)

WordPress plugin that protects WPAdverts classifieds with ARMember-aware access rules.

## Features

- Protects individual adverts, archives, categories, publishing pages, management pages, blocks, shortcodes, and advert REST routes.
- Stops WPAdverts shortcodes and blocks before they run for an unauthorized visitor, wherever they are placed, so a form embedded in a post, widget, or the login destination page cannot save or delete an advert.
- Default mode permits logged-in users with an active ARMember account.
- Optional strict mode requires an active ARMember account with an effective, non-suspended plan.
- Configurable destination pages for logged-out and logged-in unauthorized visitors.
- Profile-synchronized advert contact name and email.
- Configurable display-name or first-and-last-name contact source.
- Preserves administrator access if ARMember is unavailable.
- Includes Git Updater metadata for GitHub release installs.

## Requirements

- WordPress 7.2+
- PHP 8.4+
- WP Adverts (`wpadverts`)
- ARMember Lite (`armember-membership`)

Both are declared in the `Requires Plugins` header, so WordPress blocks
activation until they are installed and active.

ARMember premium requires ARMember Lite and installs it, so a premium site
already has `armember-membership` active and needs no header change.

## Installation

1. Install the packaged zip from [GitHub Releases](https://github.com/renatobo/wpadverts-armember/releases).
2. Activate **WP Adverts <> ARMember**.
3. Open **Settings → WP Adverts <> ARMember**.
4. Choose the access requirement and unauthorized-visitor destination.

WPAdverts and ARMember must be installed and configured on the same WordPress site.

## Access modes

### Active ARMember account

Allows administrators and logged-in users whose ARMember primary status is active. ARMember adds every registered WordPress user to its member table as active, so this admits any account ARMember has not deactivated. On sites with open registration, anyone who signs up gets access; use the valid-plan mode to restrict classifieds to members with a plan.

### Active account with a valid plan

Allows administrators and ARMember users whose account is active and who have at least one effective, non-suspended plan.

Strict mode accepts positive integers and their decimal strings without leading zeros. Missing suspension metadata means no suspensions. Malformed plan or suspension lists deny ordinary users access. Administrators retain access.

Protected frontend responses request private, no-store caching. Exclude these URLs from any CDN or page cache that serves requests before WordPress runs, and purge previously cached copies.

## Advert contact information

Frontend New Advert and Manage Advert forms display Contact Person and Email as read-only profile information. The plugin synchronizes those values from the advert owner's ARMember-associated WordPress account.

The contact name can use either:

- The ARMember/WordPress display name
- The account's first and last name, falling back to the display name when both are empty

The email remains stored in WPAdverts metadata so contact forms, notifications, and payment integrations continue to work.

## Privacy note

The plugin protects WordPress routes and REST data. Standard attachment URLs under `wp-content/uploads` remain directly accessible and should not be used for sensitive private files without a separate authenticated-media solution.

## Development

Requirements:

- PHP 8.4 or newer
- Composer 2 for metadata validation, linting, and tests
- `zip`, `unzip`, and `rsync` for packaging

Useful commands:

```bash
composer validate --strict --no-check-lock
composer install
composer lint
composer test
./build.sh
```

See [AGENTS.md](AGENTS.md) for repository-specific engineering and release rules and [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidance.

## Releases

Release notes live in [`release-notes/`](release-notes/). Packaged releases should use matching plugin-header and `readme.txt` versions.

GitHub Releases is the primary distribution channel. Merging a pull request labelled `release` into `main` runs the release workflow, which tags the version and attaches the installable ZIP. Pushing a tag alone does not publish.

## Project files

- `wpadverts-armember.php` — plugin bootstrap and version metadata
- `includes/class-wpaag-plugin.php` — access rules and administrator settings
- `assets/` — administrator styles and project artwork
- `readme.txt` — WordPress plugin metadata and changelog
- `release-notes/` — release-specific notes
- `build.sh` — reproducible ZIP packaging
- `release.sh` — retirement guard; see `AGENTS.md` for labelled-PR releases

## License

GPL v2 or later.

## WordPress 7.2 compatibility

Admin entry and protected-page cache directives were checked on WordPress 7.2. See [compatibility details](COMPATIBILITY.md) for ARMember edition limitations.
