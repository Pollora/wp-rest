# Changelog

All notable changes to `pollora/wp-rest` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.2] - 2026-12-31

### Changed

- `pollora/discovery` 0.4 is accepted next to the 0.1 to 0.3 lines and 1.x. Its only break is the cache manager, which this package does not use: nothing to do on a project.

### Changed

- Development only, nothing to do on a project: require the Patchwork commit that fixes directory iteration (antecedent/patchwork#235) until it is released, so a mutation score is not computed from broken test runs.

## [2.0.4] - 2026-11-26

### Fixed

- `WpRestDiscovery` registered no route, and only logged an error, when its discovery ran without a reflection cache: the contract (`DiscoveryInterface`) makes the cache optional, but the class dereferenced it. It now reflects through a cache of its own when none is given.

### Security

- `Can(parameter:)` answers 403 (401 when logged out) when the named request parameter is absent or is not a positive integer, instead of calling `current_user_can('edit_post', null)`, which WordPress resolves against the global `$post`.

### Upgrade notes

- A route using `Can('edit_post', parameter: 'id')` now refuses a request whose `id` is not a positive integer. The value is now passed to WordPress as an int. A custom meta capability that takes another kind of identifier through `parameter` (a slug, a UUID) is now always refused: write a `Permission` class that reads the parameter itself.

## [2.0.3] - 2026-11-23

### Changed

- Accepts `pollora/discovery` ^0.3 (`^0.1 || ^0.2 || ^0.3 || ^1.0`)

## [2.0.2] - 2026-11-23

### Changed

### Security

- Route callbacks no longer put back the current user captured when the route was registered. WordPress logs the user out of a cookie request that carries no nonce (`rest_cookie_check_errors()`) after the routes are registered, and the stale user was restored for the permission check and the handler, which undid that CSRF protection. `current_user` is no longer in the globals `WpGlobals::wrap()` captures by default; `WpGlobals::addEssentialGlobal('current_user')` still adds it.

### Added

- An integration suite (`tests/Integration`, `composer test:integration`) that registers routes with the real REST server and answers requests against a real WordPress and database. It is kept out of the default test run and out of the Composer archive.

## [2.0.1] - 2026-11-19

### Changed

- Accepts `pollora/discovery` 0.2 (`^0.1 || ^0.2 || ^1.0`)

### Internal

- The `Architecture` test suite runs `tests/Arch.php`, which the default run left out

## [2.0.0] - 2026-10-29

A major release: a route that declares no permission is refused.

### Changed

- **A route without a permission is refused** (`rest_forbidden`, 401 for a visitor, 403 for a logged-in user). Until now it stayed public and called `_doing_it_wrong()`. Declare `permissionCallback: Everyone::class` on the routes that are public on purpose, or a permission such as `IsLoggedIn`
- The `pollora/wp-rest/private_by_default` filter now defaults to `true`. Return `false` to keep the routes without a permission public while a site migrates; WordPress is then told, with `WP_DEBUG`, which route to fix

### Removed

- The `pollora/wp_rest/private_by_default` filter name and the `WpRestRouteRegistrar::PRIVATE_BY_DEFAULT` constant, deprecated since 0.2.1. Use `pollora/wp-rest/private_by_default`

## [0.2.1] - 2026-10-26

### Changed

- The filter is named `pollora/wp-rest/private_by_default`, to follow `pollora/<module>/<event>`. The name `0.2.0` gave it, `pollora/wp_rest/private_by_default`, still works and reports itself as deprecated

## [0.2.0] - 2026-10-26

### Added

- `Pollora\WpRest\Permissions\Everyone`: declares a route public on purpose
- The `pollora/wp_rest/private_by_default` filter: return `true` to refuse every route that declares no permission, as the next major version will

### Deprecated

- A route without a permission: it stays public, and now calls `_doing_it_wrong()` with the route and the fix. The next major version refuses it. Declare `permissionCallback: Everyone::class` to keep a route public. The notice is skipped while a REST request is served, so a notice printed by `WP_DEBUG` never breaks a JSON response

## [0.1.0] - 2026-10-13

A first version for the framework's next release to build on; 1.0.0 comes with that release.

### Added

- First release, extracted from `pollora/framework` (`src/WpRest`) with its history. Class names are unchanged: `Pollora\WpRest\*`, and `Pollora\Support\WpGlobals`
- Runs without Laravel's application: controllers are built by the discovery's instance resolver, with their constructor dependencies, and custom `HandlesAttributes` attributes get the PSR-11 container given to `WpRestDiscovery`. An architecture test keeps the package to the attributes, discovery, PSR contracts and WordPress
