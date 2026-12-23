# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

## Unreleased

- fix: README, docs, commands and the yolo-prompt example name the new `~/code` paths

## v0.18.1

- chore: bump the pinned Go toolchain from 1.27.3 to 1.27.5. The image installs Go from `go.dev/dl` via `ARG GO_VERSION`, so this pin decides the toolchain every consumer container builds with; the companion change is the dark-factory `DefaultContainerImage` pin, which follows this release.

## v0.18.0

- feat: `make build` resolves `BUILD_TARGET` from a bounded sun probe - sun when reachable, local docker as the fallback. An explicit `BUILD_TARGET` always wins, and the decision prints at parse time so it is visible under `make -n`

## v0.17.2

- chore: restate the do-not-merge contract in the gate workflow

## v0.17.1

- fix: keep the rootless BuildKit build container startable. `allowPrivilegeEscalation: false` and `capabilities.drop: ["ALL"]` on that container stop `rootlesskit` from installing its uid/gid map (`newuidmap: operation not permitted`), so every cluster build died at startup; both are removed and the reason is recorded in `hack/build-job.yaml`. Also hardened the clone path: the token is scoped to its origin host, deleted on the error path as well as the success path, and refused over a non-https URL; `REF` can no longer be read as a git option; and `__CONTEXT__` is listed in the template's token table

## v0.17.0

- feat: build the image on a Kubernetes cluster with `make build BUILD_TARGET=<cluster> REF=<sha> VERSION=<tag>`, keeping the default local arm unchanged. `hack/build-cluster.sh`, `hack/cluster-alias.sh` and `hack/build-job.yaml` are vendored from `bborbe/agent-task-executor`
- fix: `build-multiarch` refuses to run when `BUILD_TARGET` is not `local`, instead of silently falling back to a local build. The cluster Job builds `linux/amd64` only, so a multi-arch cluster arm would be a lie

## v0.16.4

- chore: bump the pinned Go toolchain from 1.27.2 to 1.27.3. The image installs Go from `go.dev/dl` via `ARG GO_VERSION`, so this pin is what decides the toolchain every consumer container builds with — it is the half of the Go 1.27.3 cycle that containers actually see. The companion change is the dark-factory `DefaultContainerImage` pin, which follows this release.

## v0.16.3

- chore: bump the pinned Go toolchain from 1.27.1 to 1.27.2. The image installs Go from `go.dev/dl` via `ARG GO_VERSION`, so this pin is what decides the toolchain every consumer container builds with — it is the half of the Go 1.27.2 cycle that containers actually see. The companion change is the dark-factory `DefaultContainerImage` pin, which follows this release and closes the claude-yolo ↔ dark-factory mismatch window.

## v0.16.2

- fix: add `bsdextrautils` to the image so the `column` binary is present. The bborbe Go repos' `vulncheck` Makefile target pipes govulncheck's JSON through `column` to render its report; without it the target died with `/bin/sh: N: column: not found` in place of the table naming the vulnerable module and its fixed version. The exit code is 1 either way, so what the missing binary destroys is the diagnostic, not the verdict — an actionable security finding reduced to an opaque tooling error. `column` is not provided by `util-linux` on the bookworm base.

## v0.16.1

- feat: Bump pinned claude-code from 2.1.270 to 2.1.280

## v0.16.0

- feat: bump `@anthropic-ai/claude-code` from `2.1.233` to `2.1.270`. Deliberate pin bump per the Dockerfile procedure — smoke-tested against a freshly built image before tagging. Updates the known-good baseline used across all consumers (coding, dark-factory, openbrain, semantic-search, vault-cli).

## v0.15.3

- fix: force git HTTP/1.1 in the image build. `node:22`'s git 2.39.5 fails against GitHub's HTTP/2 smart-HTTP with `expected flush after ref listing`, then asks for credentials the build cannot answer — breaking every `make build-multiarch` from 2026-09-02 (v0.15.2 was cut but never pushed).

## v0.15.2

- fix: bump `GO_VERSION` from `1.27.0` to `1.27.1` (Go patch release). Keeps the image toolchain in step with the fleet so `go generate` mocks and `go.mod` toolchain directives don't mismatch inside dark-factory containers.

## v0.15.1

- fix: bump `GO_VERSION` from `1.26.6` to `1.27.0` (Go minor release). Keeps the image toolchain in step with the fleet so `go generate` mocks and `go.mod` toolchain directives don't mismatch inside dark-factory containers.

## v0.15.0

- feat: bump `@anthropic-ai/claude-code` from `2.1.219` to `2.1.233`. Deliberate pin bump per the Dockerfile procedure — smoke-tested against a freshly built image before tagging. Updates the known-good baseline used across all consumers (coding, dark-factory, openbrain, semantic-search, vault-cli).

## v0.14.1

- fix: bump `GO_VERSION` from `1.26.5` to `1.26.6` (Go patch release). Keeps the image toolchain in step with the fleet so `go generate` mocks and `go.mod` toolchain directives don't mismatch inside dark-factory containers.

## v0.14.0

- feat: bump `@anthropic-ai/claude-code` from `2.1.197` to `2.1.219`. Deliberate pin bump per the Dockerfile procedure — smoke-tested against a freshly built image before tagging. Updates the known-good baseline used across all consumers (coding, dark-factory, openbrain, semantic-search, vault-cli).

## v0.13.3

- fix(dockerfile): add `sharing=locked` to the two apt `--mount=type=cache` blocks so concurrent `linux/amd64` + `linux/arm64` legs of `make build-multiarch` don't collide on `/var/lib/apt/lists/lock` (`E: Could not get lock … held by process 0`, apt exit 100). Build-time-only — does not change image content.

## v0.13.2

- fix(entrypoint): auto-discover mounted marketplace plugins and pass `--plugin-dir` for each on every headless `claude` invocation. Claude Code 2.1.197 (pinned since v0.13.1) stopped auto-loading enabled marketplace plugins in `--print`/headless mode, so plugin slash commands (e.g. `/dark-factory:generate-prompts-for-spec`, `/dark-factory:audit-prompt`) reported `Unknown command` and broke dark-factory's spec→prompt generation and prompt auditing. Prompt execution was unaffected (no slash commands). Fixes generation/auditing for all consumers (coding, dark-factory, openbrain, semantic-search, vault-cli) without pinning Claude Code back.

## v0.13.1

- fix: bump Go toolchain `1.26.4` → `1.26.5` (patch release) so the image matches the fleet Go version and avoids dark-factory container go.mod mismatch.

## v0.13.0

- feat: bump `@anthropic-ai/claude-code` from `2.1.169` to `2.1.197` (Sonnet 5 default at 1M-token window, background-agent auto-resume, 16 bug fixes). Validated by `dark-factory healthcheck` passing all seven probes against the freshly built image — the same probe that caught the 2026-06-27 marketplace-consent regression, so the `Unknown command: /dark-factory:generate-prompts-for-spec` failure does not recur.

## v0.12.0

- feat: allow YOLO container egress to the host's claude-code-router (or any host-side service). `files/tinyproxy-allowlist` now whitelists `^host\.docker\.internal$`, and `scripts/yolo-run.sh` adds `--add-host=host.docker.internal:host-gateway` to the `docker run` line (no-op on macOS Docker Desktop where the alias is built-in; required on Linux). Enables `ANTHROPIC_BASE_URL=http://host.docker.internal:8788` inside the container to reach the host router for unified provider routing + observability across interactive `clauder` sessions and dark-factory containers.

## v0.11.1

- fix: pin `@anthropic-ai/claude-code` to `2.1.169` instead of `latest`. Floating `latest` made every image rebuild a silent upstream-regression risk — landed on 2026-06-27 when `v0.11.0` (built later than `v0.10.1`) picked up a Claude release whose marketplace-consent gate broke headless `claude -p` plugin discovery, killing dark-factory spec generation with `Unknown command: /dark-factory:generate-prompts-for-spec`. `2.1.169` is the version that shipped in `claude-yolo:v0.10.1` and is the last release verified against dark-factory's scenario suite. Bump procedure documented in README — smoke-test required before tagging. Override at build time with `--build-arg CLAUDE_CODE_VERSION=…` for the deliberate-bump path.

## v0.11.0

- feat: add `vllm.seibert.tools` to `files/tinyproxy-allowlist`; sort entries alphabetically.

## v0.10.5

- fix: `debug_setpriv` in `files/entrypoint.sh` now uses nested setpriv (`setpriv ... -- setpriv --dump`) instead of `setpriv --reuid=... --dump`. `--dump` is standalone-only and v0.10.3 produced `setpriv: --dump is incompatible with all other options`. Nested form runs `--dump` as the transitioned child so the reported uid/gid/groups/caps match what the exec'd `claude` process actually sees.

## v0.10.4

- fix: `scripts/yolo-run.sh` forwards host `DEBUG` env var into the container, so `DEBUG=1 yolo-run.sh ...` actually triggers the firewall + setpriv debug paths in `files/entrypoint.sh` (previously dropped on the floor).
- fix: `scripts/yolo-run.sh` substitutes `${CLAUDE_YOLO_IMAGE}:${CLAUDE_YOLO_VERSION}` in the `docker run` invocation (image tag was hardcoded `:latest`, ignoring the `CLAUDE_YOLO_VERSION` override declared in v0.10.2). Adds `CLAUDE_YOLO_IMAGE` env var (default `docker.io/bborbe/claude-yolo`) for registry/name override.
- feat: log line now includes the resolved `${image}:${version}` for clarity.

## v0.10.3

- feat: `files/entrypoint.sh` honors `DEBUG=1` for setpriv calls — prints `setpriv --dump` (resulting uid/gid/groups/caps) and the upcoming command to stderr before each `exec setpriv ... claude ...` invocation. Useful for diagnosing privilege-drop or capability inheritance issues inside the container.

## v0.10.2

- feat: `scripts/yolo-run.sh` falls back to `TARGET_DIR` as mount point when target is not a git repo (enables ad-hoc runs in `/tmp` and other non-git directories instead of failing with `ERROR: Not in a git repository`).
- feat: `scripts/yolo-run.sh` honors `CLAUDE_YOLO_VERSION` env var (default `latest`) for image tag override.

## v0.10.1

- docs: add operational guides — `docs/network-firewall.md` (tinyproxy + iptables architecture), `docs/troubleshooting.md` (lock files, proxy, attach, build failures), `docs/yolo-run.md` (script reference), `docs/yolo-prompt.md` (prompt-execution reference).

## v0.10.0

- feat: `scripts/yolo-run.sh` now auto-loads `~/.claude-yolo/env` if present and accepts `--env-file <path>` (Docker-native flag, repeatable). Enables passing secrets like `GH_TOKEN` / `NPM_TOKEN` into the container without mounting host shell config.

## v0.9.1

- bump Go to 1.26.4

## v0.9.0

- feat: add `@ast-grep/cli` to the image (new `ARG ASTGREP_VERSION=latest`) so the pr-reviewer agent's mechanical-rules step can run.

## v0.8.1

- fix: make one-shot prompt file readable by `node` user (was mode 0600 owned by root; `setpriv` to `node` user could not read it). Affects `docker run -e YOLO_PROMPT="..."` callers (e.g. `./scripts/yolo-run.sh` with an inline prompt). dark-factory was unaffected because it uses `YOLO_PROMPT_FILE` with a pre-mounted file.
- feat: `scripts/yolo-run.sh` now passes `ANTHROPIC_BASE_URL`, `ANTHROPIC_AUTH_TOKEN`, and `ANTHROPIC_MODEL` through to the container (safe under `set -u` via `${VAR:-}` fallback), enabling MiniMax and other Anthropic-compatible alt-provider routing from the host shell.

## v0.8.0

- feat: honor `ANTHROPIC_MODEL` env var for model selection (preferred over legacy `YOLO_MODEL`; falls back to `YOLO_MODEL`, then `sonnet`). Required for dark-factory and Anthropic-compatible alt-providers (MiniMax, etc.) to route correctly when `ANTHROPIC_BASE_URL` is set.

## v0.7.0

- feat: allow `api.minimax.io` through tinyproxy egress filter for MiniMax Anthropic-compatible API

## v0.6.3

- chore: bump Go to 1.26.3

## v0.6.2

- bump updater to v0.23.2 (drops obsolete tools.go-era replaces from migrated projects, stops auto-adding the four cellbuf/go-header/go-diskfs/ginkgolinter replaces)

## v0.6.1

- bump updater to v0.22.0 (adds --no-git mode for hideGit containers)

## v0.6.0

- feat: Add `YOLO_OUTPUT=json` mode that emits raw stream-json to stdout without the formatter (useful for external processing)
- feat: Richer stream-formatter output — session init stats, tool error flags, bash failure tails, Edit diff previews, Agent prompt/reply, TodoWrite progress, and final duration/cost/token stats

## v0.5.4

- Allow `console.anthropic.com` in tinyproxy allowlist (fixes `/login` OAuth timeout)
- Bump tinyproxy LogLevel from Error to Connect for proxy debugging

## v0.5.3

- Update Go to 1.26.2

## v0.5.2

- fix: Remove hardcoded Go module cache volume mount from yolo-run.sh

## v0.5.1

- Update updater from v0.17.23 to v0.20.5
- Update coding guidelines paths in example CLAUDE.md
- Add autoRelease flag to dark-factory config

## v0.5.0

- feat: Make Claude config directory configurable via CLAUDE_YOLO_DIR env var (defaults to ~/.claude-yolo)

## v0.4.3

- Fix multi-arch build by creating `/home/node/.cache` directory before switching to node user

## v0.4.2

- Pass prompt via stdin file redirect instead of shell variable interpolation to avoid quoting issues with special characters

## v0.4.1

- Skip UID remapping when workspace owner is root (fixes Docker Desktop for Mac)
- Add buildkit inline cache to multi-arch build

## v0.4.0

- Add runtime UID remapping via `/etc/passwd` edit to match host workspace owner
- Replace `sudo` with `setpriv` for dropping privileges (fixes TTY passthrough for interactive mode)
- Run entrypoint as root, drop to remapped `node` user via `setpriv --reuid/--regid`
- Remove Go build cache from image to reduce size and avoid slow chown at startup
- Replace `gosu` dependency with `setpriv` (built-in `util-linux`)

## v0.3.2

- Add multi-arch build support (linux/amd64 + linux/arm64) via docker buildx

## v0.3.1

- Update updater tool from v0.15.1 to v0.17.23
- Consolidate all ARG declarations at top of Dockerfile

## v0.3.0

- feat: add `[HH:MM:SS]` timestamp prefix to all stream-formatter output lines

## v0.2.9

- Merge custom `.gitconfig-extra` into container gitconfig if mounted

## v0.2.8

- Allow `bitbucket.seibert.tools` over HTTPS (proxy allowlist) and SSH/git port 7999 (tinyproxy ConnectPort + iptables)

## v0.2.7

- Add `safe.directory` config to prevent VCS status error in entrypoint

## v0.2.6

- Pin updater tool to fixed version (v0.15.1) in Dockerfile

## v0.2.5

- Update Go version from 1.26.0 to 1.26.1 in Dockerfile
- Remove CLAUDE.md from git tracking
- Rename updater pin prompt (remove number prefix)

## v0.2.4

- Add prompt to pin updater to fixed version (v0.15.1) in Dockerfile

## v0.2.3

- Move specs directory structure

## v0.2.2

- Allow `go.dev`, `dl-cdn.alpinelinux.org`, and `www.python.org` in tinyproxy firewall

## v0.2.1

- Allow `pypi.org` and `files.pythonhosted.org` in tinyproxy firewall for Python projects

## v0.2.0

- Add `YOLO_OUTPUT` env var: set to `print` for raw text output via `claude --print` (default: stream-json + formatter)

## v0.1.2

- Add `uv` package manager and `bborbe/updater` tool to Docker image

## v0.1.1

- Add dark-factory config and prompt directories
- Fix completed prompt format to use YAML frontmatter

## v0.1.0

- Add configurable model via `YOLO_MODEL` env var (default: `sonnet`, auto-resolves to latest)
- Update default model from `claude-sonnet-4-5` to `sonnet` (no more version pinning)

## v0.0.9

- Reformat CHANGELOG.md to follow Changelog Writing Guide (flat list, proper SemVer preamble, remove `### Added/Fixed/Changed` subsections)
- Sort tinyproxy-allowlist entries alphabetically

## v0.0.8

- Replace IP-based firewall (ipset/dig/aggregate) with tinyproxy domain-based filtering
- Simplify init-firewall.sh: remove DNS resolution at startup
- Remove `ipset`, `dnsutils`, `aggregate` from container image
- Fix CDN-backed domains (api.osv.dev, storage.googleapis.com) breaking due to IP rotation after container init
- Add domain allowlist at `/etc/tinyproxy/allowlist` for easy domain management
- Add HTTP_PROXY/HTTPS_PROXY env vars set automatically in entrypoint

## v0.0.7

- Add `YOLO_PROMPT_FILE` env var to read prompt from mounted file (avoids shell escaping issues with `-e` flag)

## v0.0.6

- Fix bare key access in stream-formatter.py with `.get()` to prevent crash on malformed JSON
- Fix `git -C` replaced with `cd && git` in yolo-run.sh
- Fix README Configuration section to match actual Makefile variables
- Add missing yolo-prompt.sh usage documentation to README
- Add stream-formatter.py to project structure in README
- Wrap stream-formatter.py in `main()` with `__name__` guard for testability

## v0.0.5

- Fix bare key access in stream-formatter.py with `.get()` to prevent crash on malformed JSON
- Fix `git -C` replaced with `cd && git` in yolo-run.sh
- Wrap stream-formatter.py in `main()` with `__name__` guard for testability

## v0.0.4

- Fix missing `ghcr.io` and `pkg-containers.githubusercontent.com` in firewall allowlist so trivy can download vulnerability database during `make precommit`

## v0.0.3

- Fix lock file not cleaned up on exit due to trap aborting on dead container
- Fix trap quoting so `$LOCK_FILE` expands correctly
- Fix `git -C` replaced with `cd && git` in yolo-prompt.sh

## v0.0.2

- Add auto-detect version from git tags for docker image tagging
- Update `make build` to tag both versioned and `:latest` images
- Update `make upload` to push both versioned and `:latest` tags

## v0.0.1

- Add one-shot mode: pass prompt as argument to `yolo-run.sh` for automated execution
- Add `YOLO_PROMPT` environment variable support in entrypoint for prompt passthrough
- Add comprehensive README examples for both interactive and one-shot modes
- Add streaming logs to `.logs/yolo-YYYY-MM-DD-HH-MM-SS.log` with real-time output
- Add auto-gitignore `.logs/` directory in target workspace
- Add distribution setup with `~/.claude-yolo` configuration directory
- Add sample CLAUDE.md workflow configuration in `examples/`
- Add slash commands (`create-prompt.md`, `run-prompt.md`) in `commands/`
- Add `yolo-prompt.sh` helper script for executing prompts by number
- Add CI workflow with shellcheck validation (`make test`)
- Add Claude Code workflow for @claude mentions in PRs/issues
- Add `make test` and `make check` targets for shellcheck validation
- Update `yolo-run.sh` to accept optional prompt argument for one-shot execution
- Update `entrypoint.sh` to detect prompt mode and execute accordingly
- Update one-shot mode to stream output to both terminal and timestamped log file
- Update README with installation steps, directory structure diagrams, and architecture explanation
- Update container execution with `docker run -dit` for full interactivity
- Update container to support `docker attach` for live interaction (detach with Ctrl+P Ctrl+Q)
- Fix lock file to prevent parallel YOLO execution in same directory
- Fix cleanup of lock file and container on script exit/interrupt
- Fix shellcheck warnings in trap and variable quoting
