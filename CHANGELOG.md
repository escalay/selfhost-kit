# Changelog

## [1.3.1](https://github.com/escalay/selfhost-kit/compare/v1.3.0...v1.3.1) (2026-11-30)


### Fixed

* **release:** mirror a release by its version tag, also when run by hand ([#14](https://github.com/escalay/selfhost-kit/issues/14)) ([b703ffb](https://github.com/escalay/selfhost-kit/commit/b703ffbebfac4c8913ea19e023b3884852fd2adb))

## [1.3.0](https://github.com/escalay/selfhost-kit/compare/v1.2.1...v1.3.0) (2026-11-30)


### New

* **release:** copy each release to Docker Hub when asked ([#12](https://github.com/escalay/selfhost-kit/issues/12)) ([851dedc](https://github.com/escalay/selfhost-kit/commit/851dedc19f243eb14f8ab162e802b4e2c2fd7f6b))

## [1.2.1](https://github.com/escalay/selfhost-kit/compare/v1.2.0...v1.2.1) (2026-11-24)


### Fixed

* **updater:** keep what it acts on out of the state volume ([#10](https://github.com/escalay/selfhost-kit/issues/10)) ([0f0e313](https://github.com/escalay/selfhost-kit/commit/0f0e3137bdc957d87efd1c1a510c8c6b6aad7300))

## [1.2.0](https://github.com/escalay/selfhost-kit/compare/v1.1.0...v1.2.0) (2026-11-12)


### New

* add copy-in parts for CI, the upgrade test and releases ([3239a1e](https://github.com/escalay/selfhost-kit/commit/3239a1e05717047c659bde0020eee8e664681ecb))


### Fixed

* **parts:** quote a word the shell could take for a keyword ([c40194d](https://github.com/escalay/selfhost-kit/commit/c40194d18525c6a109557050fa291652624b72b0))
* **parts:** run without the executable bit, which a copied file loses ([d46dd04](https://github.com/escalay/selfhost-kit/commit/d46dd0423c3f32893de3d5d3c4edb7f3971506e8))

## [1.1.0](https://github.com/escalay/selfhost-kit/compare/v1.0.1...v1.1.0) (2026-11-11)


### New

* publish a signed example and prove each release against it ([ffcf6fd](https://github.com/escalay/selfhost-kit/commit/ffcf6fdc5d6421c37c249ac7d426c61bf55bfa80))


### Fixed

* **updater:** limit how long starting a release may take ([874bbb1](https://github.com/escalay/selfhost-kit/commit/874bbb1750ca04e66376805bfaa2890e30757ec4))

## [1.0.1](https://github.com/escalay/selfhost-kit/compare/v1.0.0...v1.0.1) (2026-11-11)


### Fixed

* **updater:** carry a cosign that reads the signatures release workflows make ([f90f431](https://github.com/escalay/selfhost-kit/commit/f90f431d8e431382d41910ced0b082c43b6a2ca2))

## 1.0.0 (2026-11-11)


### New

* add the updater ([a8c2a6b](https://github.com/escalay/selfhost-kit/commit/a8c2a6bb726cdd47af01f2574390020307360cbb))
