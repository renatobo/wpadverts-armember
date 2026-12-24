=== WP Adverts <> ARMember ===
Contributors: droc
Tags: wpadverts, armember, membership, access-control
Requires at least: 7.2
Tested up to: 7.2
Requires PHP: 8.4
Requires Plugins: wpadverts, armember-membership
Stable tag: 0.6.0
License: GPLv2 or later

Restricts WPAdverts pages, listings, category archives, and REST routes to ARMember users.

== Description ==

The default access mode permits administrators and logged-in users whose
ARMember account is active. ARMember registers every WordPress user as an
active member, so this mode admits any logged-in account ARMember has not
deactivated. A stricter setting requires an active ARMember account with at
least one effective, non-suspended membership plan.

Configure the access mode and the destination pages for logged-out and
logged-in unauthorized visitors under Settings > WP Adverts <> ARMember.

Protected frontend surfaces include:

* Individual `advert` posts and their attachment pages
* The `advert` post type archive and feeds
* `advert_category` archives
* Pages containing WPAdverts list, search, category, publish, or manage blocks
* WPAdverts blocks and shortcodes wherever they render
* REST routes that expose adverts, including advert media and comments
* Search results and the core XML sitemap

Standard files in WordPress uploads remain directly accessible. This plugin
protects pages and REST data, not attachment-file URLs.

== Requirements ==

WP Adverts (`wpadverts`) and ARMember Lite (`armember-membership`) are declared
as required plugins, so WordPress blocks activation until both are active.

ARMember premium (the `armember` plugin folder) requires ARMember Lite and
installs it, so a premium site already satisfies the `armember-membership`
dependency. Do not edit the `Requires Plugins` header.

== Changelog ==

= 0.6.0 =
* Requires WordPress 7.2 and PHP 8.4. Sites on older versions keep the previous release.
* Stop WPAdverts shortcodes and blocks before their callbacks run for unauthorized visitors. Earlier versions only blanked the output, so a publish or manage form placed outside a protected page, or on the destination page, could still process a submission.
* Protect classifieds embedded in any singular content, not only pages.
* Block a media or comment update that attaches an unattached item to an advert.
* Read plan and suspension lists through `arm_get_user_meta()` when ARMember provides it.
* Reject malformed plan and suspension lists in strict mode and send no-cache headers for protected frontend requests.
* Declare WordPress 7.2 compatibility.
* Update the PHPUnit minimum and align the documentation with the Settings menu label.

= 0.5.0 =
* Closed bypasses through `?post_type[]=advert` archives and feeds and through mixed-case REST routes.
* The default access mode now requires an active ARMember account.
* Removed adverts from the XML sitemap and from REST media and comment results for unauthorized visitors.
* Protected attachment pages of advert images.
* Added a logged-in visitor destination setting and fixed redirect URLs on subdirectory installs.
* Removed the hardcoded `login-2` default destination page. Choose a destination in the settings if you never saved them.

= 0.4.1 =
* Displayed the plugin as "WP Adverts <> ARMember" on the Plugins screen, Settings menu, and settings page. Installation identifiers are unchanged.

= 0.4.0 =
* Closed REST access-control bypasses through oEmbed, search, media, and comment routes.
* Removed adverts from frontend and REST search results for unauthorized visitors.
* Blanked WPAdverts blocks and shortcodes rendered from block-theme templates, template parts, patterns, and widgets.
* Denied WPAdverts admin-ajax actions, including the public contact and gallery endpoints, to unauthorized visitors.
* URL-encoded the `redirect_to` value on login redirects.
* Raised requirements to WordPress 7.0 and PHP 8.0, and declared WP Adverts and ARMember Lite as required plugins.

= 0.3.0 =
* Made Contact Person and Email read-only on frontend New Advert and Manage Advert forms.
* Synchronized advert contact metadata from the advert owner's ARMember/WordPress profile.
* Added display-name and first-and-last-name contact name sources.
* Prevented submitted read-only contact values from overriding profile data.

= 0.2.0 =
* Added ARMember-aware protection for WPAdverts pages, listings, taxonomies, blocks, shortcodes, and REST routes.
* Added recognized-user and valid-membership access modes.
* Added a WordPress page selector for the unauthorized-visitor destination.
* Added branded settings UI, GitHub/Git Updater metadata, artwork, and release documentation.
* Preserved administrators' access when ARMember is unavailable.

= 0.1.0 =
* Initial release.
