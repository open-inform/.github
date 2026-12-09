# Working in the OpenInform organization profile

This is the `open-inform/.github` repository. Its public organization page is
`profile/README.md`, with images under `profile/assets/`. It is not the
controller, plugin, or parent coordination repository.

## Scope

Use this repository only for organization-wide profile content and shared
community files that intentionally belong here. Implementation, device
support, deployment instructions, and component test commands belong in the
owning repository.

The parent `open-inform/openinform-project` checkout contains a tracked
`.github-org/` mirror of the public profile. Keep that mirror and this
repository's public profile consistent when changing the same content.

## Documentation rules

Write for first-time evaluators and contributors. Use plain language and direct
links to the owning repository. Keep protocol, licensing, security, and device
compatibility claims consistent with the current public implementation.

For new-device work, link to the controller's
`docs/device-onboarding-cookbook.md`. Configuration-profile work also needs
`docs/device-support.md`. Do not copy the full cookbook into the profile.

Use absolute GitHub URLs for links across repositories. Confirm that the target
file exists on the named public branch before publishing a profile link. Use
relative paths such as `assets/openinform-overview.png` for profile images so
GitHub resolves them inside this repository.

Do not include credentials, private host names or addresses, real device keys,
raw packet captures, customer data, or proprietary firmware. A hardware result
must identify the tested model and conditions and must not imply untested
configuration or router-management support.

OpenInform is independent. Ubiquiti and UniFi are Ubiquiti Inc. trademarks.
Controller and plugin references must not imply affiliation, endorsement, or
sponsorship by Ubiquiti.

## Review and publication

Review both the source Markdown and rendered organization page. Check links,
image loading, and the page while logged out after publication. Do not claim
that a new cross-repository link works until its target is publicly available.

Follow the configured git policy. Do not push or publish changes without an
explicit request.
