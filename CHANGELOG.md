# Change log

Plugin versioning is derived from Moodle releases, it does not comply with the semantic versioning standard.

The format of this change log follows the advice given at [Keep a CHANGELOG](https://keepachangelog.com).

## [Unreleased]

### Changed

- `tool/muloginas:loginas` capability is now defined in user context, this allows tenant managers
  to log in as members of their tenant; add the capability to existing Tenant manager role if necessary

### Fixed

- log out from Incognito window did not terminate the log-in-as session, regression caused by MDL-84662 in Moodle 5.3.1

### Added

- Czech translation and AI-produced previews of German, French, Italian, Portuguese and Spanish translations
