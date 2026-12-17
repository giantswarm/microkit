# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).



## [Unreleased]

### Fixed

- Update `golang.org/x/net` to v0.64.0, `golang.org/x/crypto` to v0.59.0 and `golang.org/x/text` to v0.44.0 to fix known vulnerabilities. This raises the `go` directive to 1.26.0.
- Update the `architect` orb to v10.21.0, whose nancy step scans only the packages the module builds.

## [1.0.4] - 2025-09-17

### Changed

- Replace gopkg.in/yaml.v3 with go.yaml.in/yaml/v3

## [1.0.3] - 2025-02-20

- Dependency updates

## [1.0.2] - 2025-01-08

- Dependency updates

## [1.0.1] - 2024-04-09

- Dependency updates

## [1.0.0] - 2021-12-14

### Changed

- Upgrade to Go 1.17
- Upgrade github.com/go-kit/kit v0.10.0 to v0.12.0
- Upgrade github.com/giantswarm/microerror v0.2.0 to v0.4.0
- Upgrade github.com/giantswarm/micrologger v0.3.1 to v0.6.0
- Upgrade github.com/giantswarm/versionbundle v0.2.0 to v1.0.0
- Upgrade github.com/spf13/viper v1.7.1 to v1.10.0
- Update github.com/spf13/cobra v1.0.0 to v1.3.0
- Upgrade giantswarm/architect 0.11.0 to 4.8.1
- Remove github.com/bketelsen/crypt replacement

## [0.2.2] - 2020-09-02

### Security

- Update Go modules including security fix for github.com/bketelsen/crypt.

## [0.2.1] 2020-04-09

### Added

- Add `NOT_YET_AVAILABLE` code.



## [0.2.0] 2020-03-23

### Changed

- Switch from dep to Go modules.
- Use architect orb.



## [0.1.1] 2020-03-20

### Updated

- Use released versions of Giant Swarm libraries.



## [0.1.0] 2020-02-13

### Added

- First release.



[Unreleased]: https://github.com/giantswarm/microkit/compare/v1.0.4...HEAD
[1.0.4]: https://github.com/giantswarm/microkit/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/giantswarm/microkit/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/giantswarm/microkit/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/giantswarm/microkit/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/giantswarm/microkit/compare/v0.2.2...v1.0.0
[0.2.2]: https://github.com/giantswarm/microkit/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/giantswarm/microkit/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/giantswarm/microkit/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/giantswarm/microkit/compare/v0.1.0...v0.1.1

[0.1.0]: https://github.com/giantswarm/microkit/releases/tag/v0.1.0
