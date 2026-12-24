# wpadverts-armember compatibility status

## WordPress 7.2 and plugin 0.6.0

The Settings menu and plugin link were verified. A simulated protected request on WordPress 7.2 generated private and no-store cache directives. The 38 tests passed with 83 assertions using ARMember stubs. On WordPress 7.2 with WPAdverts 2.3.2, the `[adverts_add]` callback and a `wpadverts/*` block callback did not run for a logged-out visitor and ran once for an administrator. Live member plan transitions and external caches were not tested.

ARMember premium 8.1.1 requires and installs ARMember Lite, so the `armember-membership` dependency header is correct on premium sites. Premium defines `arm_get_user_meta()`; Lite does not, and the plugin falls back to `get_user_meta()` there.

Re-run 2026-12-24 with ARMember Premium 8.3 and Lite 6.5 active on WordPress 7.2: the smoke check passes (guest shortcode and block callbacks do not run).

## Historical source review

Reviewed 2026-10-31; plugin **0.5.0**, local HEAD `858e69831d38c7917972737691658d4a70b24d92`.

| Target | Source assessment |
| --- | --- |
| ARMember premium 8.0 + WordPress 7.1.4 | Conditional: premium activation header issue |
| ARMember Lite 6.2 + WordPress 7.1.4 | Source-compatible; membership policy caveat |

Both editions expose `arm_is_member_active` and plan/suspended-plan user meta. Premium retains the two plan filters used here; absent filters on Lite simply leave the supplied meta unchanged. Account-active status alone is intentionally the default policy, not proof of paid membership; strict mode subtracts suspended plans. Premium-only activation is blocked by the Lite dependency header.

Validation: 29 tests / 38 assertions passed; tests use stubs, not either installed edition. PHP syntax checks passed under PHP 8.5.12. **No runtime test on WordPress 7.1.4 was performed.** Existing `Tested up to` headers remain unchanged.

Source archives: premium `armember_8.0.zip`; Lite `armember-membership_6.2.zip`. The originally supplied `armemberlite_6.2.zip` contains premium 8.0 and was not used as Lite evidence.
