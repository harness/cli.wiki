# Harness CLI for CI: Migration plan from hcli

This guide helps customers and Harness Customer Success teams migrate from the legacy `hcli` helper to the unified `harness` CLI. It covers discovery, preparation, command conversion, validation, production rollout and rollback for CI pipelines, templates, scripts and build images.

**Required action:** identify every use of `hcli`, test the corresponding `harness` commands, and complete production cutover before March 15, 2027. Start with the migration plan and use the command mapping for implementation.

**Harness CLI**

GitHub repo: <https://github.com/harness/cli>
Documentation: <https://developer.harness.io/harness-platform/new-experience/harness-cli/cli>

**Deprecation notice:** `hcli` reaches **end of support on March 15, 2027**. Before then, replace `hcli` calls in your pipelines, templates, scripts, and build images with the `harness` CLI. Existing pipelines are not switched off on that date, but `hcli` will no longer receive bug fixes or new features.

## Summary

| Item | Details |
| --- | --- |
| **Deprecated tool** | `hcli` |
| **Replacement tool** | `harness` CLI ([github.com/harness/cli](https://github.com/harness/cli)) |
| **Deprecation announced** | December 11, 2026 |
| **End of support** | **March 15, 2027** |
| **Who is affected** | Anyone who runs `hcli` in a Run step, step template, shell script, or custom build image |
| **What breaks on the end-of-support date** | Nothing is switched off on that date. After it, `hcli` receives no fixes and no new features, and is not tested against new Harness CI releases. |
| **Typical effort** | Update installation and command syntax, then review flags and behaviour changes. Most pipelines need no logic changes. |

## Benefits of migrating

| Benefit | What you get |
| --- | --- |
| **New features and fixes** | All new capabilities ship only in the `harness` CLI. |
| **Wider coverage format support** | JaCoCo, Clover, Cobertura, and Coveralls in addition to Go and LCOV, auto-detected per file. |
| **More control in pipelines** | Global `--timeout`, `--debug`, and `--profile`. Coverage uploads can target a different scope with `--target-scope`, and support `--exclude` and `--tags`. |
| **No credential setup in steps** | Harness CI injects credentials for CI commands. No `harness auth login` is needed. |
| **Built-in help and discovery** | `harness <verb> <noun> --help` for any command, and `harness list noun --matrix` to list all nouns and verbs. |
| **One tool beyond CI** | The same binary manages other Harness resources, so scripts and workstations need one install. |
| **Maintained platform support** | Builds for macOS, Linux, and Windows on `amd64` and `arm64`, with checksum-verified installs. |

## Deprecation timeline and support policy

| Phase | Dates | What happens |
| --- | --- | --- |
| 1. **Announcement** | December 11, 2026 | Deprecation announced in release notes, in docs, and to CI administrators. `hcli` and `harness` both work till cut off date. |
| 2. **Migration window** | December 11, 2026 to March 15, 2027 | Plan the migration at the earliest. `hcli` will only receive CVE fixes for critical defects. Harness Support recommends to use new `harness` cli command. |
| 3. **End of support** | March 15, 2027 | `hcli` is deprecated with no fixes or new features. Support requests about `hcli` receive migration guidance. |
| 4. **Retirement** | After March 15, 2027 | Harness will stop distributing `hcli` and remove it from Harness-managed images. |

All new capabilities are available only in the `harness` CLI.

## What changes

| Area | hcli | harness |
| --- | --- | --- |
| Command grammar | `hcli <command> <subcommand>` | `harness <verb> <noun>[:variant]` |
| Distribution | Single binary | Core binary, plus plugins for some features such as Test Intelligence |
| Coverage formats | Go, LCOV | Go, LCOV, JaCoCo, Clover, Cobertura, Coveralls (auto-detected) |
| Logging flags | `--log-level`, `--verbose`, `HCLI_VERBOSE` | `--debug` |
| Command timeout | not available | Global `--timeout <seconds>` |
| Pipeline authentication | Environment variables | Credentials injected by Harness CI. No `harness auth login` needed. |

## Who is affected

You are affected if any of the following run `hcli`:

| Where `hcli` is used | Affected | Action |
| --- | --- | --- |
| Run steps in pipeline YAML (Git or inline) | Yes | Replace the commands. Add an install step if `harness` is not in the image. |
| Step and stage templates (account, org, project) | Yes | Update the template. Every pipeline that uses it is fixed in one change. |
| Shell scripts called from pipelines | Yes | Replace the commands in the script. |
| Custom build images (Docker, VM, self-hosted runner) that bundle `hcli` | Yes | Install `harness` in the image and remove `hcli`. |
| Test Intelligence steps (`htx`, test reports, test management, agents) | Yes | Replace the commands and install the `cli-plugin-hcli` plugin. |
| Local developer use of `hcli` (for example `cov analyze`) | Yes | Use the `harness` equivalent. |
| Pipelines that never call `hcli` | No | No action. |

## Migration plan

**Suggested ownership:**

- The customer CI or platform owner maintains the inventory and approves cutover
- Pipeline and image owners implement and test their changes
- Customer Success coordinates milestones and escalates blockers
- Harness Support helps investigate migration issues.

**Suggested tracking:** record each affected pipeline or template, owner, commands and dependencies, target wave, validation evidence, rollback version, and status or blocker. Include downstream consumers of shared templates and images.

Plan the migration, from discovery through decommissioning, depending on the number of pipelines and build images. Complete validation and production cutover before the end-of-support date.

| Phase | Activities | Exit criteria |
| --- | --- | --- |
| 1. **Discover** | Find uses of `hcli` in repositories, inline pipelines, templates, scripts, and images. See [Find every use of hcli](#1-find-every-use-of-hcli). | A list of pipelines, templates, and images, with the `hcli` commands each uses. |
| 2. **Prepare** | Choose and test an installation method, confirm the CLI is available in each execution environment, and prepare a non-production project. Check `harness --version` and required plugins. | Install method decided. Test project ready. |
| 3. **Convert** | Replace commands using the [command mapping](#command-mapping). Update shared templates and build images first, and verify which consumers use the updated versions. | Changes merged on a branch. No `hcli` references remain in converted files. |
| 4. **Validate** | Run converted pipelines in the test project and complete the [validation checklist](#5-validate). | All checks pass. |
| 5. **Cut over** | Roll out to production by team or business criticality. Keep the previous commit or image tag available for [rollback](#rollback). | All production pipelines use `harness`. |
| 6. **Decommission** | Remove `hcli` from images and scripts. Re-run the discovery search. | Search finds no `hcli` references. |

`hcli` and `harness` are independent binaries and can be installed side by side. Migrate one pipeline or template at a time, and leave `hcli` in place until the last pipeline is validated.

## Command mapping

### Core CLI commands

These are built into the `harness` binary.

| hcli | harness |
| --- | --- |
| `hcli annotate` | `harness execute annotate` |
| `hcli errors validate` | `harness execute error:validate` |
| `hcli errors evaluate` | `harness execute error:evaluate` |
| `hcli cov analyze` | `harness execute coverage:analyze` |
| `hcli cov upload` | `harness push coverage` |
| `hcli cov wait-until` | `harness execute coverage:wait_until` |
| `hcli artifact upload` | `harness push pipeline_artifact` |
| `hcli artifact download` | `harness pull pipeline_artifact` |

### Test Intelligence commands

| hcli | harness |
| --- | --- |
| `hcli htx -- <cmd>` | `harness execute tests -- <cmd>` |
| `hcli test-reports upload` | `harness push test_report --files <glob>` |
| `hcli test-management set` | `harness update test-marking` |
| `hcli test-management flaky get` | `harness get flaky-tests` |
| `hcli test-management quarantine get` | `harness get quarantined-tests` |
| `hcli test-management policy get` | `harness get test-policies` |
| `hcli test-management policy set` | `harness update test-policies --file <json>` |
| `hcli agents download` | `harness create test-agent` |
| `hcli agents setup` | `harness update test-agent` |
| `hcli identity token` | `harness create identity-token --name <name>` |

Test Intelligence commands are provided by the separate `cli-plugin-hcli` plugin; install it with `harness install plugin` (see `harness install plugin --help`). `hcli htx print-hashes` has no equivalent in the plugin.

Run `harness <verb> <noun> --help` to see the flags for any command.

### Examples

**Annotation**

```sh
hcli annotate --context build-status --style info --summary "Build run"

harness execute annotate --context build-status --style info --summary "Build run"
```

**Error Rules**

```sh
hcli errors validate --yaml-path ./errors.yaml
harness execute error:validate --yaml-path ./errors.yaml
```

**Coverage: analyze locally**

```sh
hcli cov analyze --file coverage.out
harness execute coverage:analyze --file coverage.out
```

**Coverage: upload with diff coverage against main**

```sh
hcli cov upload --file coverage.out --base-branch origin/main
harness push coverage --file coverage.out --base origin/main
```

**Coverage: quality gate**

```sh
hcli cov wait-until --gte 80 --patch-gte 70
harness execute coverage:wait_until --gte 80 --patch-gte 70 --wait-timeout 10m
```

**Artifacts**

```sh
hcli artifact upload ./build/app.zip
harness push pipeline_artifact ./build/app.zip
```

**Test Intelligence**

```sh
hcli htx -p 4 -- mvn test
harness execute tests -p 4 -- mvn test
```

## Behavior changes to review

| Area | Change | Action |
| --- | --- | --- |
| `--base-branch` | Renamed to `--base` on `push coverage`. | Update scripts. |
| `--file` on test reports | `hcli test-reports upload --file` is `--files` on `push test_report` (repeatable). | Update scripts. |
| `coverage:wait_until` thresholds | A threshold of `0` is treated as not set. If it is the only threshold, the command fails with a "no threshold" error. | Use a threshold greater than `0`. |
| `coverage:wait_until` timeouts | `--wait-timeout` (default `5m`) bounds polling. `--interval` (default `10s`) sets the poll frequency. The global `--timeout` is separate and terminates the whole process. | Set `--wait-timeout` for long-running coverage processing. |
| `push coverage` options | Adds `--target-scope <account>/<org>/<project>`, `--exclude`, and `--tags`. Account, SCM, branch, commit, pipeline, execution, and pull request are auto-detected in CI. | Optional. |
| `coverage:analyze` options | Adds `--exclude`, `--patch`, `--base`, and `--head`. | Optional. |
| Annotations | Still a silent no-op unless `CI_ENABLE_HARNESS_ANNOTATIONS=true` or `PIPE_HARNESS_ANNOTATIONS=true`. `HARNESS_ANNOTATIONS_FILE` still sets the output path. | None. |
| Artifact commands | `push` and `pull pipeline_artifact` run only inside a Harness pipeline step. They do not fall back to a CLI profile. | Do not call them from a workstation. |
| Logging | `--log-level`, `--verbose`, and `HCLI_VERBOSE` are replaced by `--debug`. | Update scripts that set them. |

## Migrate your pipelines

### 1. Find every use of hcli

Search every repository that holds pipelines, templates, scripts, or Dockerfiles:

```bash
grep -rnE '(^|[^A-Za-z0-9_-])hcli([^A-Za-z0-9_-]|$)' .
```

Also check:

- Pipelines stored inline in Harness rather than in Git.
- Step and stage templates at account, org, and project level.
- Custom Docker, VM, and runner images that bundle `hcli`.

### 2. Install harness

Choose the method that matches your environment.

**Check execution isolation before rollout.** An installation in one Run step might not be available in another step or container. Ensure the binary and any required plugin are present on the `PATH` in every environment that runs a migrated command. For repeatable deployments, consider a version-pinned custom image or an approved shared installation method. Verify your installation and plugin setup against the Harness CLI documentation before production use.

**Install in the pipeline (quickest):**

```yaml
- step:
    type: Run
    name: Install harness CLI
    identifier: install_harness_cli
    spec:
      shell: Sh
      command: |-
        curl -fsSL https://raw.githubusercontent.com/harness/cli/main/install.sh | sh -s -- --core --non-interactive --install-dir /usr/local/bin
        harness --version
```


**Restricted or air-gapped networks.** Mirror the release archive and checksums file internally, then install manually. On Windows, set `HARNESS_INSTALL_BASE_URL` to the mirror when you run `install.ps1`.

**Windows:**

```powershell
$env:HARNESS_NONINTERACTIVE=1; $env:HARNESS_CORE_ONLY=1; irm https://raw.githubusercontent.com/harness/cli/main/install.ps1 | iex
```

### 3. Convert the commands

Update shared step templates and build images first so one change fixes every pipeline that uses them.

The following script applies the listed command substitutions in place. It does not convert `htx print-hashes`, `test-management`, `agents`, `identity token`, or flags other than `--base-branch`. Run it on a branch, review every change in the diff, and use the command mapping and behaviour changes to complete the remaining updates. The substitutions are text-based and can also change comments or examples.

```sh
git ls-files '*.yaml' '*.yml' '*.sh' 'Dockerfile*' | xargs perl -pi -e '
  s/\bhcli annotate\b/harness execute annotate/g;
  s/\bhcli errors validate\b/harness execute error:validate/g;
  s/\bhcli errors evaluate\b/harness execute error:evaluate/g;
  s/\bhcli cov analyze\b/harness execute coverage:analyze/g;
  s/\bhcli cov upload\b/harness push coverage/g;
  s/\bhcli cov wait-until\b/harness execute coverage:wait_until/g;
  s/\bhcli artifact upload\b/harness push pipeline_artifact/g;
  s/\bhcli artifact download\b/harness pull pipeline_artifact/g;
  s/\bhcli htx --/harness execute tests --/g;
  s/\bhcli test-reports upload\b/harness push test_report/g;
  s/(harness push test_report.*)--file\b/$1--files/g;
  s/(harness push coverage.*)--base-branch/$1--base/g;
'
```

### 4. Authentication

Do not run `harness auth login` in a pipeline. Harness CI injects credentials into the step:

| Command | Credentials |
| --- | --- |
| `execute annotate`, `execute error:*`, `execute coverage:analyze` | None. These run locally. |
| `push coverage`, `execute coverage:wait_until` | `HARNESS_COVERAGE_SERVICE_TOKEN` and `HARNESS_COVERAGE_SERVICE_ENDPOINT`, injected by CI. Outside a pipeline, these use the active CLI profile. |
| `push pipeline_artifact`, `pull pipeline_artifact` | `HARNESS_HAR_TOKEN` and `HARNESS_HAR_URL`, injected by CI. Pipeline steps only. |

Run `harness auth status` to see which mode is active. See [auth.md](https://github.com/harness/cli/blob/main/docs/auth.md).

### 5. Validate

Run each converted pipeline in a non-production project and confirm:

- `harness --version` prints in the step log and the install step succeeds.
- Annotations appear on the step (with annotations enabled for your account).
- Coverage reports appear for the execution, and the `wait_until` gate passes and fails as expected.
- Artifacts appear in the registry under the expected name and version, and `pull` retrieves them.
- Test reports, and Test Intelligence selection and quarantine behavior, match a previous `hcli` run (if used).
- The step exit code matches the previous run for both passing and failing cases.

**Release gate:** record the test execution links and results for each affected workflow, including failing cases and shared-template consumers. The customer owner should approve each production wave only after applicable checks pass and a previous working commit or image is available. If validation fails, stop the wave, investigate and repeat the checks before proceeding.

### 6. Cut over and decommission

Roll out to production in waves. After all pipelines pass, remove `hcli` from build images and scripts, and re-run the search from step 1.

## Rollback

Both binaries can coexist, so rollback is a revert:

1. Revert the pipeline, template, or image change to the previous version.
2. Confirm the previous run succeeds.
3. Open a support case with the failing command, its output, and `harness --version`.

Rollback is possible only while `hcli` is still available in your environment. Plan to finish cutover before March 15, 2027.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `harness: command not found` | The install step did not run, or the install directory is not on `PATH`. Check `--install-dir`. |
| `unknown command` | `hcli` syntax was used. Check the [mapping](#command-mapping) or run `harness <verb> <noun> --help`. |
| A Test Intelligence command is unknown | The `cli-plugin-hcli` plugin is not installed. |
| `unknown flag: --base-branch` | Use `--base`. |
| `<variable> is required in pipeline mode` | The command ran outside a Harness CI step, or CI did not inject the token. Run `harness auth status`. |
| `coverage:wait_until` fails with a "no threshold" error | Pass at least one of `--gt`, `--gte`, `--patch-gt`, `--patch-gte` with a value greater than `0`. |
| Installer download fails | Network policy blocks GitHub. Use a mirror and the manual install. |
| `execute annotate` shows no annotation | The feature gate is off. Set `CI_ENABLE_HARNESS_ANNOTATIONS=true` or enable it for your account. |

## Deprecation and end-of-life

| Date | Status of `hcli` | Meaning |
| --- | --- | --- |
| Before December 11, 2026 | **Supported** | Fully supported. |
| December 11, 2026 | **Deprecated** | Deprecation announced. Still works. Critical defects are fixed. |
| March 15, 2027 | **End of support (EOL)** | No fixes or new features. Not tested against new Harness CI releases. Support provides migration guidance only. |
| After March 15, 2027 | **Retired** | Harness will stop distributing `hcli` and remove it from Harness-managed images. Existing copies may stop working with future Harness CI releases. |

## FAQs

**Will my pipelines stop working on March 15, 2027?**  
No change is made to existing pipelines on that date. After it, `hcli` is unsupported, and Harness will stop distributing it. Complete your migration before then.

**Can I run `hcli` and `harness` side by side?**  
Yes. They are independent binaries. But recommendation is to migrate to `harness` cli to get the latest features.

**Do I need an API key for `harness` in pipelines?**  
No. Harness CI injects credentials into the step.

**Does `harness` run on Windows and on Arm?**  
Yes. Builds are published for macOS, Linux, and Windows on `amd64` and `arm64`.

**Where do I find the flags for a command?**  
Run `harness <verb> <noun> --help`. To list all nouns and verbs, run `harness list noun --matrix`. See the [Command Reference](Command-Reference).
