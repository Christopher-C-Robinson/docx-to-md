# Changelog

All notable changes to this project will be documented in this file.

## [0.1.21] – 2027-01-01

### Changed
- bump js-yaml from 3.15.2 to 3.15.3 (#204)
- override glob 14.0.7 to 14.0.9 (alerts #210, #211) (#203)
- override tar to 8.2.3 (alert #209) (#202)
- override tar to 8.2.1 (alert #208) (#201)
- override minimatch to 11.0.25 (alert #207) (#200)
- bump @babel/core (#199)
- override vulnerable tar to 8.1.12 (alerts #178-#202) (#198)
- bump the dev-dependencies group with 4 updates (#197)
- bump the production-dependencies group with 2 updates (#196)
- bump the dev-dependencies group with 2 updates (#195)
- bump the dev-dependencies group with 4 updates (#194)
- bump cross-spawn to 7.1.2 and tar to 7.5.24
- override vulnerable minimatch to 11.0.10 and glob 13 to 14.0.7

## [0.1.20] – 2026-12-01

### Fixed
- make TypeScript 7.0.2 installable (supersedes #182) (#184)

### Changed
- bump the dev-dependencies group with 4 updates (#190)
- bump electron (#189)
- bump express-rate-limit (#188)
- Harden web conversion UX for in-flight processing and repeated actions (#124)
- bump the dev-dependencies group with 4 updates (#187)
- bump the production-dependencies group with 2 updates (#186)
- Guard single-file download actions during active conversion (#122)
- Use derived source names for markdown and ZIP downloads (#123)
- override vulnerable minimatch to 11.0.6 (#185)
- bump the production-dependencies group with 2 updates (#183)
- bump electron (#181)
- bump @babel/plugin-transform-modules-commonjs to 8.0.1 with @babel/core 8; CI/Docker on Node 22/24 (Babel 8 needs Node >=22.18) (#130)
- bump electron from 42.11.16 to 45.2.0 (#128)
- bump @types/node from 25.9.0 to 26.6.6 (#129)
- bump the dev-dependencies group across 1 directory with 7 updates (#180)
- bump the production-dependencies group across 1 directory with 3 updates (#179)
- bump actions/setup-node from 6 to 7 (#131)
- bump undici from 6.27.0 to 6.29.1 (#178)
- bump handlebars from 4.7.9 to 4.7.10 (#177)
- bump electron from 42.2.0 to 42.11.16 (#176)
- bump ip-address from 10.2.0 to 10.7.5 (#174)
- bump proxy-addr from 2.0.7 to 2.0.8 (#173)
- bump body-parser from 2.2.2 to 2.4.0 (#172)
- bump multer from 2.2.0 to 2.5.0 (#170)
- bump fast-uri from 3.1.3 to 3.1.9 (#169)
- bump qs from 6.15.3 to 6.17.1 (#168)
- bump brace-expansion from 1.1.14 to 1.1.21 (#165)
- bump js-yaml from 3.14.2 to 3.15.2 (#151)
- bump @babel/core from 7.29.0 to 7.29.7 (#148)
- bump @xmldom/xmldom from 0.8.13 to 0.8.15 (#146)

## [0.1.19] – 2026-08-01

### Fixed
- update archiver 8.0.0 API usage and fix Jest ESM compatibility

### Changed
- Merge pull request #126 from Christopher-C-Robinson/dependabot/npm_and_yarn/tar-7.5.19
- Merge pull request #125 from Christopher-C-Robinson/dependabot/npm_and_yarn/qs-6.15.3
- Merge pull request #117 from Christopher-C-Robinson/dependabot/npm_and_yarn/dev-dependencies-4b051cb70c
- bump tar from 7.5.11 to 7.5.19
- bump qs from 6.15.0 to 6.15.3
- Merge pull request #109 from Christopher-C-Robinson/dependabot/npm_and_yarn/archiver-8.0.0
- resolve merge conflicts from main branch
- bump the dev-dependencies group across 1 directory with 3 updates
- Merge pull request #116 from Christopher-C-Robinson/dependabot/github_actions/actions/checkout-7
- Merge pull request #115 from Christopher-C-Robinson/dependabot/npm_and_yarn/form-data-4.0.6
- Merge pull request #114 from Christopher-C-Robinson/dependabot/npm_and_yarn/multer-2.2.0
- Merge pull request #112 from Christopher-C-Robinson/dependabot/npm_and_yarn/commander-15.0.0
- Merge pull request #111 from Christopher-C-Robinson/dependabot/npm_and_yarn/tmp-0.2.7
- Merge pull request #110 from Christopher-C-Robinson/dependabot/npm_and_yarn/electron-42.2.0
- bump actions/checkout from 6 to 7
- bump form-data from 4.0.5 to 4.0.6
- bump multer from 2.1.1 to 2.2.0
- bump commander from 14.0.3 to 15.0.0
- bump tmp from 0.2.5 to 0.2.7
- bump electron from 41.6.1 to 42.2.0
- bump archiver from 7.0.1 to 8.0.0

## [0.1.18] – 2026-05-19

### Added
- add update detection and notification for CLI, server/web, and Electron

### Fixed
- make CLI update box alignment fully dynamic
- address code review feedback (box alignment, null check, param cleanup)

### Changed
- Merge pull request #106 from Christopher-C-Robinson/copilot/add-update-detection-feature
- Initial plan

## [0.1.17] – 2026-05-19

### Added
- add PDF conversion support for docx and markdown
- add bidirectional MD<->DOCX conversion (Markdown to DOCX)

### Fixed
- align api extension validation messages with accepted formats
- normalize pdf naming and validate cli output format flag
- use WeakMap registry for md upload path to prevent path-injection taint

### Changed
- Merge pull request #83 from Christopher-C-Robinson/copilot/add-bidirectional-conversion
- Merge remote-tracking branch 'origin/main' into copilot/add-bidirectional-conversion
- Merge pull request #89 from Christopher-C-Robinson/dependabot/npm_and_yarn/typescript-6.0.2
- Merge pull request #102 from Christopher-C-Robinson/copilot/add-pdf-output-support
- Merge origin/main and resolve dependency conflicts
- Merge pull request #100 from Christopher-C-Robinson/dependabot/npm_and_yarn/dev-dependencies-78c66241c3
- Merge pull request #104 from Christopher-C-Robinson/dependabot/npm_and_yarn/ip-address-10.2.0
- Merge remote-tracking branch 'origin/main' into dependabot/npm_and_yarn/ip-address-10.2.0
- bump the dev-dependencies group across 1 directory with 3 updates
- bump ip-address from 10.1.0 to 10.2.0 (via audit fix)
- Merge pull request #98 from Christopher-C-Robinson/dependabot/npm_and_yarn/brace-expansion-1.1.14
- Merge pull request #97 from Christopher-C-Robinson/dependabot/npm_and_yarn/lodash-4.18.1
- Merge pull request #96 from Christopher-C-Robinson/dependabot/npm_and_yarn/electron-41.1.0
- Merge pull request #94 from Christopher-C-Robinson/dependabot/npm_and_yarn/production-dependencies-da8410312b
- Merge pull request #92 from Christopher-C-Robinson/dependabot/npm_and_yarn/path-to-regexp-8.4.2
- Merge pull request #85 from Christopher-C-Robinson/dependabot/npm_and_yarn/handlebars-4.7.9
- clarify pdf download filename variable naming
- Merge pull request #84 from Christopher-C-Robinson/dependabot/npm_and_yarn/multi-bf05dc1ecf
- address review nits in pdf conversion updates
- tighten pdf download naming and web format validation helpers
- Initial plan
- bump brace-expansion from 1.1.12 to 1.1.14
- bump lodash from 4.17.23 to 4.18.1
- bump electron from 41.0.2 to 41.1.0
- bump the production-dependencies group with 2 updates
- bump path-to-regexp from 8.3.0 to 8.4.2
- bump typescript from 5.9.3 to 6.0.2
- bump handlebars from 4.7.8 to 4.7.9
- bump picomatch
- Initial plan

## [0.1.16] – 2026-04-01

### Changed
- Merge pull request #81 from Christopher-C-Robinson/dependabot/npm_and_yarn/electron-41.0.2
- Merge pull request #80 from Christopher-C-Robinson/dependabot/npm_and_yarn/production-dependencies-34c8b0b41c
- Merge pull request #79 from Christopher-C-Robinson/dependabot/npm_and_yarn/dev-dependencies-0b6febc27d
- Merge pull request #78 from Christopher-C-Robinson/dependabot/npm_and_yarn/tar-7.5.11
- bump electron from 40.8.0 to 41.0.2
- bump the production-dependencies group with 2 updates
- bump the dev-dependencies group with 2 updates
- bump tar from 7.5.10 to 7.5.11

## [0.1.15] – 2026-03-10

### Fixed
- use resolveWithSymlinks helper to handle both existing and non-existing paths
- resolve targetPath via realpathSync in isPathWithinDirectory
- break req.file.path taint chain using diskStorage + WeakMap
- remove duplicate isPathWithinDirectory from auto-fix commit
- replace sh-ulimit with prlimit and remove path from warn log
- remediate CodeQL path injection and shell injection security alerts

### Changed
- Merge pull request #77 from Christopher-C-Robinson/copilot/remediate-codeql-security-alerts
- Potential fix for code scanning alert no. 33: Uncontrolled data used in path expression
- Initial plan

## [0.1.14] – 2026-03-10

### Changed
- Merge pull request #72 from Christopher-C-Robinson/dependabot/github_actions/actions/upload-artifact-7
- Merge pull request #73 from Christopher-C-Robinson/dependabot/github_actions/actions/setup-node-6
- Merge pull request #74 from Christopher-C-Robinson/dependabot/github_actions/actions/download-artifact-8
- Merge pull request #75 from Christopher-C-Robinson/dependabot/github_actions/actions/checkout-6
- bump actions/checkout from 4 to 6
- bump actions/download-artifact from 4 to 8
- bump actions/setup-node from 4 to 6
- bump actions/upload-artifact from 4 to 7

## [0.1.13] – 2026-03-07

### Added
- improve installer to place app in correct system directories for each OS

### Fixed
- ignore workflow commits in release detection
- move changelog update to publish job to prevent orphan entries on failed builds

### Changed
- Merge pull request #69 from Christopher-C-Robinson/copilot/improve-install-behavior
- Merge pull request #71 from Christopher-C-Robinson/copilot/fix-changelog-inconsistencies
- Address PR review feedback for installer behavior
- Initial plan
- Initial plan

## [0.1.12] – 2026-03-07

### Added
- add one-command cross-platform installer scripts
- add code signing and notarization for seamless Windows/macOS installs

### Fixed
- restore valid GitHub Actions versions and Windows release shell
- fix invalid electron-builder.yml configuration schema
- scope signing secrets by workflow target os

### Changed
- Merge pull request #67 from Christopher-C-Robinson/codex/fix-build-issues-from-recent-changes
- Improves package install reliability in CI and script
- v0.1.11 [skip ci]
- Merge pull request #66 from Christopher-C-Robinson/codex/github-mention-fix-invalid-electron-builder.yml-schema-for
- Unset empty signing secrets before Electron packaging
- v0.1.10 [skip ci]
- Merge pull request #65 from Christopher-C-Robinson/copilot/fix-electron-builder-schema
- Keep mac notarization enabled in electron-builder config
- Initial plan
- v0.1.9 [skip ci]
- Merge pull request #63 from Christopher-C-Robinson/copilot/add-unified-install-scripts
- fix installer script review feedback
- Initial plan
- Merge pull request #61 from Christopher-C-Robinson/copilot/improve-installer-and-signing
- Initial plan
- Merge pull request #59 from Christopher-C-Robinson/add-copilot-instructions-and-agent-md-files
- Adds PR review workflow guidelines to docs
- Adds mirrored agent instruction docs for project tooling

## [0.1.11] – 2026-03-07

### Added
- add one-command cross-platform installer scripts
- add code signing and notarization for seamless Windows/macOS installs

### Fixed
- fix invalid electron-builder.yml configuration schema
- scope signing secrets by workflow target os

### Changed
- Merge pull request #66 from Christopher-C-Robinson/codex/github-mention-fix-invalid-electron-builder.yml-schema-for
- Unset empty signing secrets before Electron packaging
- v0.1.10 [skip ci]
- Merge pull request #65 from Christopher-C-Robinson/copilot/fix-electron-builder-schema
- Keep mac notarization enabled in electron-builder config
- Initial plan
- v0.1.9 [skip ci]
- Merge pull request #63 from Christopher-C-Robinson/copilot/add-unified-install-scripts
- fix installer script review feedback
- Initial plan
- Merge pull request #61 from Christopher-C-Robinson/copilot/improve-installer-and-signing
- Initial plan
- Merge pull request #59 from Christopher-C-Robinson/add-copilot-instructions-and-agent-md-files
- Adds PR review workflow guidelines to docs
- Adds mirrored agent instruction docs for project tooling

## [0.1.10] – 2026-03-07

### Added
- add one-command cross-platform installer scripts
- add code signing and notarization for seamless Windows/macOS installs

### Fixed
- fix invalid electron-builder.yml configuration schema
- scope signing secrets by workflow target os

### Changed
- Merge pull request #65 from Christopher-C-Robinson/copilot/fix-electron-builder-schema
- Keep mac notarization enabled in electron-builder config
- Initial plan
- v0.1.9 [skip ci]
- Merge pull request #63 from Christopher-C-Robinson/copilot/add-unified-install-scripts
- fix installer script review feedback
- Initial plan
- Merge pull request #61 from Christopher-C-Robinson/copilot/improve-installer-and-signing
- Initial plan
- Merge pull request #59 from Christopher-C-Robinson/add-copilot-instructions-and-agent-md-files
- Adds PR review workflow guidelines to docs
- Adds mirrored agent instruction docs for project tooling

## [0.1.9] – 2026-03-07

### Added
- add one-command cross-platform installer scripts
- add code signing and notarization for seamless Windows/macOS installs

### Fixed
- scope signing secrets by workflow target os

### Changed
- Merge pull request #63 from Christopher-C-Robinson/copilot/add-unified-install-scripts
- fix installer script review feedback
- Initial plan
- Merge pull request #61 from Christopher-C-Robinson/copilot/improve-installer-and-signing
- Initial plan
- Merge pull request #59 from Christopher-C-Robinson/add-copilot-instructions-and-agent-md-files
- Adds PR review workflow guidelines to docs
- Adds mirrored agent instruction docs for project tooling

## [0.1.8] – 2026-03-07

### Added
- download markdown and media as zip
- deterministic image ordering based on document flow
- clean Word auto-generated accessibility alt text from images
- render images in markdown preview by rewriting media paths to API URLs

### Fixed
- eliminate codeql path taint in mammoth rename flow
- resolve codeql path warning and windows test paths
- harden zip downloads and validate archive contents
- harden mammoth image renaming path handling
- keep markdown table cell images inline
- rewrite preview image paths after markdown render
- preserve inline image placement in markdown AST serializer
- reset copy button label after clipboard failure with timeout

### Changed
- Merge pull request #46 from Christopher-C-Robinson/copilot/feat-deterministic-image-ordering
- Improves upload cleanup with stricter validation
- Improves DOCX upload handling and media asset ordering
- Allow Windows short-name paths in DOCX input validation
- Fix image filename sanitization to preserve 404 on missing assets
- Merge main and harden extractMedia path validation
- Improves session and asset path validation and sanitization
- Writes images to sequential filenames for deterministic ordering
- Potential fix for code scanning alert no. 27: Uncontrolled data used in path expression
- Potential fix for code scanning alert no. 26: Uncontrolled data used in path expression
- Merge pull request #58 from Christopher-C-Robinson/copilot/feat-download-markdown-and-media-zip
- Merge pull request #56 from Christopher-C-Robinson/copilot/improve-inline-image-placement
- Merge pull request #54 from Christopher-C-Robinson/copilot/improve-github-markdown-preview
- Merge branch 'main' of https://github.com/Christopher-C-Robinson/docx-to-md into copilot/improve-github-markdown-preview
- Reuse markdown-it renderer and disable typographer
- Merge pull request #50 from Christopher-C-Robinson/copilot/fix-image-rendering-markdown
- Merge pull request #48 from Christopher-C-Robinson/copilot/clean-alt-text-in-markdown
- attach alt-text JSDoc to cleanAltText
- Merge pull request #52 from Christopher-C-Robinson/copilot/add-copy-to-clipboard-button
- replace marked with markdown-it for GitHub-compatible preview
- add markdown-it.min.js vendor bundle
- Initial plan
- Initial plan
- Initial plan
- Initial plan
- Initial plan
- Initial plan
- Initial plan

## [0.1.7] – 2026-03-06

### Fixed
- correct mammoth style map syntax and add missing default style mappings

### Changed
- Merge pull request #44 from Christopher-C-Robinson/copilot/fix-mammoth-style-warnings
- Initial plan

## [0.1.6] – 2026-03-06

### Added
- add automated monthly release workflow with manual trigger
- add --inline-images flag to embed images as Base64 data URIs

### Fixed
- address auto-release workflow review comments
- resolve ci test portability and regex risk
- harden and make inline image extraction reliable
- add default Mammoth style mappings for common unrecognized DOCX styles

### Changed
- Merge pull request #42 from Christopher-C-Robinson/copilot/create-monthly-release-workflow
- Initial plan
- Merge pull request #40 from Christopher-C-Robinson/dependabot/npm_and_yarn/dev-dependencies-b90b2bda72
- Merge pull request #36 from Christopher-C-Robinson/dependabot/github_actions/actions/download-artifact-8
- Merge pull request #37 from Christopher-C-Robinson/dependabot/github_actions/actions/upload-artifact-7
- Merge pull request #38 from Christopher-C-Robinson/dependabot/github_actions/actions/setup-node-6
- Merge pull request #39 from Christopher-C-Robinson/dependabot/github_actions/actions/checkout-6
- bump the dev-dependencies group with 3 updates
- bump actions/checkout from 4 to 6
- bump actions/setup-node from 4 to 6
- bump actions/upload-artifact from 4 to 7
- bump actions/download-artifact from 4 to 8
- Merge pull request #35 from Christopher-C-Robinson/copilot/setup-dependabot-security-settings
- clarify security tooling prerequisites in README
- Merge pull request #33 from Christopher-C-Robinson/copilot/fix-lint-error-plist-type-definition
- Merge pull request #31 from Christopher-C-Robinson/copilot/add-inline-image-embedding
- add dependabot.yml and document security features in README
- Initial plan
- Fix TS2688: add explicit types array to tsconfig.json to prevent implicit plist type resolution
- Initial plan
- Merge pull request #29 from Christopher-C-Robinson/copilot/fix-mammoth-conversion-warnings
- Initial plan
- Initial plan

## [0.1.0] – Unreleased

### Added
- Initial project structure with TypeScript strict mode
- Pluggable engine adapter interface (`EngineAdapter`)
- Pandoc adapter with GFM/CommonMark output, media extraction, Lua filter support
- Mammoth adapter with HTML→Markdown pipeline via Turndown + GFM plugin
- LibreOffice adapter (headless soffice)
- Engine auto-detection registry (`resolveEngine`)
- CLI: `docx2md convert` and `docx2md batch` commands
- Internal AST type system
- `MarkdownFormatter` for AST→Markdown serialization
- `AssetManager` with zip-slip path sanitization
- Document metadata extractor
- Unit tests: style mapping, list indentation, table policy, path sanitization
- Integration tests: Pandoc and Mammoth adapters
- GitHub Actions CI workflow (Ubuntu, macOS, Windows)
- Dockerfile with Pandoc
- Documentation: architecture, engines, limitations
- SECURITY.md with threat model and CHANGELOG.md
