# ALOps GitHub Actions - changelog

Each release pins the ALOpsV3.Module version it was built with. Newest release first.

## ALOpsV3.Module 0.1.11971-alpha (2026-12-29)

<!-- alops-release module="0.1.11971-alpha" commit="ffd3852cb545061bfb1ed72cd7d6017df3582399" build="11971" -->

The actions of this release install ALOpsV3.Module 0.1.11971-alpha. Set the environment variable `alops_module_latest` to any value to use the newest module instead.

_Previous release not found in the history: the newest changes are listed._

- Enhance cleanup logic for staging directories in ALOps modules (ffd3852cb)
- Update YamlDotNet package version to 18.1.2 in project and test dependencies (42a3505d1)
- B28 - DockerCreate@3 sas_token works for a private artifact storage (PR 838)
- B26 - Licence, artifact, ruleset and script URLs no longer logged with their SAS token (PR 837)
- B27 - Licence messages name the real refusal reason; Alops_Gdpr read in any casing (PR 836)
- F09 - ALOpsBCPT@3: BCPT suite runs with baseline comparison and regression thresholds (PR 832)
- F10 - ExtensionAPI@3 what_if plan, deployment report and dependency impact assessment (PR 831)
- F07 - Private NuGet feeds in AppCompiler@3, per-feed credentials in NuGetDownload@3 (PR 830)
- F02 - AppTest@3 code coverage: Cobertura, HTML report, Code Coverage tab, optional minimum (#880, #575) (PR 828)
- B25 - Quote single-dash arguments to native programs (blanked by script protection) (PR 826)
- Fix main build: commit tools/BuildDependencies.psd1 (I04); .gitignore ignored every *.psd1 (d8fbcf7c4)
- Fix main build: MCP tests use a v1-only task that has no v3 version (ALOpsAppTest@3 exists since F01); lock file for the MCP test project (5b7a855fb)
- F05 - AppCompiler@3 compile_selection: compile changed projects and their dependents (PR 825)
- F11 - ALOps MCP server (alops-mcp): task reference, snippets, pipeline validation, error explanations (PR 824)
- I04 - Supply chain: proprietary licence, locked dependencies, SBOM and checksums, Sign stage (skip until configured, then enforced) (PR 823)
- I04 - Verify downloads before they run: altool and dotnet tool NuGet signatures, Windows SDK installer, pinned OpenAPI packages, DockerExec script_sha256 (PR 822)
- F01 part 6 - AppTest@3 reruns failed tests and reports flaky tests (#339) (PR 821)
- F04 - Breaking-change check on AppCompiler@3 against the previous release (PR 820)
- I05 - Telemetry: derived country, pseudonymous OrgHash, 90-day retention (PR 819)
- F01 part 5 - ALOpsAppTest@3: the test task (Docker, on-prem server), GitHub #725 (PR 817)
- F03 - Secretless authentication: workload identity federation and managed identity (PR 1: BC and Admin Center tasks) (PR 816)
- B24 - altool Analyzers folder: junction on Windows, copy fallback, repair (PR 815)
- I05 - Stable error codes, a job summary per step, opt-out telemetry with result and duration (PR 814)
- B12 - AppCompiler Parallel mode: custom and settings.json analyzers, generate_report_layouts (PR 812)
- F01 - Part 3: Get-ALOpsV3AppTestInfo and ALOPS_CONTAINS_TESTS in AppCompiler@3 (#725) (PR 811)
- Regenerate ALOpsTranslationCheck wrappers (stale since I06) (PR 810)
