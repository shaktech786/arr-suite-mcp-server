# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-12-25

### Fixed
- The published wheel left out the `clients`, `routers` and `utils` subpackages, so `arr-suite-mcp` installed from PyPI failed with `ModuleNotFoundError: No module named 'arr_suite_mcp.clients'` (#3). Packages are now discovered automatically, and CI installs the built wheel and imports the server from it.

### Added
- `sonarr_get_calendar` MCP tool — retrieve upcoming episodes within a configurable date range (defaults to 7-day window from today)
- `radarr_get_calendar` MCP tool — retrieve upcoming movie releases within a configurable date range (defaults to 7-day window from today)
