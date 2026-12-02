# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [v0.7.0] - 2026-12-02

### Added
- Enable `core/file` block.

### Changed
- Button blocks are styled as per the design system.
- Bump `kahlan` to v`^6.1` to fix test suite errors.
- Print the inline body class script with `wp_print_inline_script_tag()` so CSP nonces can be applied.
- updated `iguana-theme` and `iguana-extras` to v1.1

## [v0.6.0] - 2026-04-07

### Added
- [Rebranded colour palette and assets](https://github.com/alphagov/govuk-frontend/blob/main/CHANGELOG.md#use-the-refreshed-govuk-brand-if-youre-not-using-nunjucks).
- `data-module` to skip link, [to improve screen reader announcements](https://github.com/alphagov/govuk-frontend/blob/main/CHANGELOG.md#include-javascript-for-skip-link-to-improve-screen-reader-announcements).

### Changed
- Replace the header navigation with the new [service-navigation component](https://github.com/alphagov/govuk-frontend/blob/main/CHANGELOG.md#make-it-easier-to-navigate-complex-services-with-the-service-navigation-component).
  - Add `aria-hidden="true"` to service navigation button.
- Replace deprecated header class with `govuk-header__service-name`, [to reflect latest HTML markup](https://github.com/alphagov/govuk-frontend/blob/main/CHANGELOG.md#update-references-to-govuk-header__link--service-name-class-from-the-html-for-the-header-component).
- Update header styling to account for search bar.
- Replace the deprecated `govuk/all` with `govuk/index`, as [`govuk-frontend` will remove the `all` files in the next major release](https://github.com/alphagov/govuk-frontend/blob/main/CHANGELOG.md#importing-layers-using-all-files).
- Improve Breadcrumb accessibility by updating it to [use nav and aria-label](https://github.com/alphagov/govuk-frontend/blob/main/CHANGELOG.md#update-breadcrumbs-to-use-nav-and-aria-label).
- Update the `<script>` snippet that appends classes to `<body>`, [to initiate `govuk-frontend` JS](https://github.com/alphagov/govuk-frontend/blob/main/CHANGELOG.md#update-the-script-snippet-at-the-top-of-your-body-tag).
- Replace logo in site header with Tudor Crown.
- Update copyright logo in site footer.
- Update favicons and align markup with [govuk-frontend recommendations](https://github.com/alphagov/govuk-frontend/blob/main/CHANGELOG.md#check-your-favicons-app-icons-and-opengraph-image-still-work).
- Update `govuk-frontend` to v6.1.
- Update `dart-sass` to latest version.
- Update `cpy-cli` to latest major version; v5.
- Update `del-cli` to latest major version; v6.
- Update `imagemin-cli` to latest major version; v8.
- Upgraded some dependencies to pick up PHP 8 deprecations

### Removed
- Unused `node-normalize-scss` package.
- Theme registration of jQuery.
- Polyfill for CSS `calc()`.
- `X-UA-Compatible` meta tag, [as support for IE<11 has been dropped](https://github.com/alphagov/govuk-frontend/blob/main/CHANGELOG.md#remove-the-x-ua-compatible-meta-tag).

## [v0.5.1] - 2024-08-08

### Changed
- Use NPM scripts rather than Grunt
- Use a generic email for the author listed in composer.json

## [v0.5.0] - 2022-02-15

### Added
- Search form in header nav
- Search results template
- Grunt task option to retain accessible attributes for SVGs when compiled
- theme.json file
- Block editor SASS files
- Block editor JS files
- Aspect Ratio helper mixin
- Word Wrap helper mixin
- Font-face helper mixin
- Shade/Tint colour helper functions

### Changed
- CI migrated from Travis to GitHub actions
- Make base typography apply across the theme more generically
- Adds `blockquote` styling which inherits the `.govuk-inset-text` class
- Restructure Sass partials to mirror structure and intent of GOV.UK Frontend
- Widen page width to `1200px`

## [v0.4.1] - 2021-08-11

### Changed
- Migrated from node-sass to dart-sass
- Moved `<head>` content to a partial, so it can be over-ridden in a child theme, without needing to over-ride the whole layout template.

## [v0.4.0] - 2021-06-10

### Added
- All hardcoded text is available for internationalization, using the 'govuk-theme' text domain

### Changed
- The layout template uses WordPress' `language_attributes()` function to generate its html `lang` attribute, rather than the attribute being hardcoded as `en`.
- Fixed missing closing bracket on "article" tag in the article-list-item partial.

## [v0.3.0] - 2021-03-16

### Changed
- Use standard core functions for pagination, rather than custom class

## [v0.2.1] - 2021-03-11

### Removed
- Superfluous meta tag and favicons that were printed directly into the page head, and could not be over-written.

## [v0.2.0] - 2021-02-23

### Added
- Default table block receives govuk styling
- Breadcrumbs
- Customisable header & footer
- `govuk_theme_class` filter wherever govuk- prefixed classes are applied

### Removed
- Comments template
- Analytics class
- Plugin dependency check class

### Changed
- Tests migrated from Peridot to Kahlan
- HTML head output tidied
- JS & CSS assets paths set via `get_template_directory_uri()`, so they'll work in child themes too

## [0.1.1] - 2020-05-26

### Changed
- WP_Mock updated to v0.3.0
- Tests refactored to make them less brittle

# [Earlier Releases]

Releases before `0.1.1` predate this changelog.
