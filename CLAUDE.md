# CLAUDE.md — GreenNode CLI

## Project overview

GreenNode CLI (`grn`) is a unified command-line tool for managing GreenNode services. Written in Go, distributed as a single binary. VKS (GreenNode Kubernetes Service) is the first service; other product teams add their own services.

- **Repo**: `GreenNodeHub/greennode-cli`
- **Docs**: https://greennodehub.github.io/greennode-cli/
- **Language**: Go (using cobra CLI framework)
- **Binary**: Single file, zero runtime dependencies

## Operational context

Operational context (incidents, invariants, farms, the Redmine task workflow) lives in the **vks-harness**
repo (`knowledge/`, `AGENTS.md`). Management farms are read-only for agents.

## Project structure

```
go/
├── main.go                          # Entry point
├── cmd/
│   ├── root.go                      # Root command + global flags + --version
│   ├── register.go                  # Blank-imports all product packages (triggers init())
│   ├── agentbase/                   # grn agentbase (default-on; -tags agentbase gate dropped at GA)
│   │   ├── agentbase.go             # AgentbaseCmd subcommand root (self-registers)
│   │   ├── access.go                # access group (agent-id/outbound-auth)
│   │   ├── context.go               # context group (switch/current/headers/decorators)
│   │   ├── helpers.go               # mustLoadConfig / newAuthProvider
│   │   ├── tools.go                 # tools group: built-in browsers (+ sessions, streams, recording; delete has confirm/--force/--dry-run)
│   │   └── tools_code_interpreter.go # tools code-interpreter + sessions + session invoke (+ async task-wait)
│   ├── vdb/                         # grn vdb (behind !vks_only tag, in development)
│   │   ├── vdb.go                   # VdbCmd parent + --user-type persistent flag
│   │   ├── CLAUDE.md                # vDB API quirks (differ from BOTH vks and vserver)
│   │   ├── relational/              # /vdb-relational — one subpackage per engine family
│   │   │   ├── instance/            # 18 commands: read + lifecycle (create/resize/start/
│   │   │   │                        #   stop/reboot/delete) + replicas + settings/secrules
│   │   │   ├── catalog/             # read-only lookups: engines/datastores/flavors/families/
│   │   │   │                        #   codes/zones/networks/subnets/volume-types/config-groups
│   │   │   ├── backup/              # list/get/create/delete/restore/get-free-storage
│   │   │   ├── configuration/       # config groups: list/get/create/update/delete/list-params
│   │   │   └── backupstorage/       # quota: list/list-packages/create/resize/delete
│   │   ├── memorystore/             # MemoryStore (Redis): 42 commands, same 5 nouns as relational
│   │   │   │                        #   but almost every path differs; no volume/resize-storage
│   │   │   ├── instance/            # 16 commands (master password instead of a db user)
│   │   │   ├── catalog/             # 9 lookups under /database/* (no zones/subnets)
│   │   │   ├── backup/ configuration/ backupstorage/
│   │   ├── postgresql/              # PostgreSQL Cluster: /vdb-postgresql + 7 relational endpoints
│   │   │   ├── cluster/             # list/get/histories/secrules/create/resize/settings/
│   │   │   │                        #   config-group/reboot/delete (+ pg- ID guard)
│   │   │   ├── catalog/             # versions/flavors/volume-types/config-groups/backup opts
│   │   │   └── backup/              # list/get/list-restore-points/create (keyed by CLUSTER id)
│   │   └── kafka/                   # Kafka: 36 commands / 35 endpoints, /vdb-kafka (NO /v1)
│   │       │                        #   envelope on 9/36 only, no pagination, no backups
│   │       ├── cluster/             # 14: read + create/delete + resize-brokers/resize-storage/
│   │       │                        #   update-volume-type + authentication/config-group/
│   │       │                        #   public-access + secrule create/delete (list-secrules
│   │       │                        #   reads cluster get — the API has no endpoint)
│   │       ├── topic/               # list/get/create/update/delete (under a cluster)
│   │       ├── user/                # + get-creds/generate-creds; permissions by topic NAME
│   │       ├── configuration/       # VERSIONED config groups: create-version instead of update
│   │       └── catalog/             # flavors/families/codes/volume-types (versions come from
│   │                                #   /database/configs, which has no command of its own)
│   ├── configure/
│   │   ├── configure.go             # Interactive setup
│   │   ├── list.go                  # grn configure list
│   │   ├── get.go                   # grn configure get
│   │   └── set.go                   # grn configure set
│   ├── register_vlb.go              # Mounts grn vlb behind //go:build !vks_only
│   ├── vlb/                         # grn vlb — noun-verb groups (see cmd/vlb/CLAUDE.md)
│   │   ├── vlb.go                   # VlbCmd parent (self-registers)
│   │   ├── completion.go            # registerCompletions() — walks the VLB tree
│   │   ├── loadbalancer/            # list/get/create/delete/resize/clone/configure-scaling/wait-active/...
│   │   ├── listener/                # list/get/create/update/delete
│   │   │   └── policy/              # L7 policies: list/get/create/update/delete
│   │   ├── pool/                    # list/get/create/update/delete/get-health-monitor
│   │   │   └── member/              # list/update (update REPLACES the member list)
│   │   ├── certificate/             # list/get/create (alias import)/delete
│   │   └── lbpackage/               # grn vlb package list (`package` is a Go keyword)
│   └── vks/
│       ├── vks.go                   # VKS parent command
│       ├── helpers.go               # Shared utilities (client, output, parsing)
│       ├── list_clusters.go         # Auto-pagination
│       ├── get_cluster.go
│       ├── create_cluster.go        # --dry-run validation
│       ├── update_cluster.go
│       ├── delete_cluster.go        # Confirm + --force + --dry-run
│       ├── list_nodegroups.go
│       ├── get_nodegroup.go
│       ├── create_nodegroup.go
│       ├── update_nodegroup.go
│       ├── update_nodegroup_metadata.go  # Update labels/tags/taints
│       ├── upgrade_nodegroup_version.go  # Upgrade node group k8s version
│       ├── list_nodes.go                 # List nodes in a node group
│       ├── delete_nodegroup.go
│       ├── list_cluster_versions.go      # Available k8s versions
│       ├── config_auto_healing.go        # Configure auto-healing
│       ├── get_cluster_events.go         # Cluster events (paginated)
│       ├── generate_kubeconfig.go        # Request kubeconfig (async)
│       ├── update_kubeconfig.go          # Fetch + merge kubeconfig
│       ├── addon_helpers.go              # Add-on validators, request flags/body, waiter evaluators, completers
│       ├── list_addon_versions.go        # Add-on catalog (GET /v1/addon-versions)
│       ├── get_addon_configuration_schema.go
│       ├── list_addons.go / get_addon.go
│       ├── create_addon.go / update_addon.go  # update is async → returns an update
│       ├── delete_addon.go               # Confirm + --force + --dry-run + --preserve
│       ├── list_updates.go / get_update.go    # Cluster/node-group/add-on updates
│       ├── addon_test.go                 # Add-on command tests
│       ├── completion.go            # registerCompletions() — wires all VKS flag value completers
│       ├── wait.go                  # Polling waiters (cluster/nodegroup/addon active+deleted, update-successful)
│       ├── wait_test.go             # Wait command tests
│       └── auto_upgrade.go          # Set/delete auto-upgrade
├── internal/
│   ├── cli/
│   │   ├── client.go                # NewClient / NewClientWithConfig / ProjectID — shared HTTP client factory
│   │   ├── waiter.go                # RunWaiter — shared polling loop for every product's wait commands
│   │   ├── completion.go            # FlagValues/FlagValuesFrom/FlagFromAPI/ExtractIDs + RegisterResourceCompleter/ResourceCompletion
│   │   ├── output.go                # Output(cmd, data) — unified JSON/table/text printing
│   │   ├── parse.go                 # ParseCommaSeparated, BuildEventsQuery helpers
│   │   └── registry.go             # RegisterService / Services — product self-registration
│   ├── config/
│   │   ├── config.go               # Config + credentials loading (INI)
│   │   └── writer.go               # ConfigFileWriter (0600 perms)
│   ├── auth/token.go                # OAuth2 Client Credentials (IAM)
│   ├── client/client.go             # HTTP client with retry + auto-refresh
│   ├── formatter/formatter.go       # JSON/Table/Text + JMESPath
│   ├── kubeconfig/
│   │   └── kubeconfig.go            # Merge kubeconfig into ~/.kube/config
│   ├── resources/
│   │   ├── vserver/
│   │   │   └── vserver.go           # vserver resource completers (vpc/subnet/ssh-key/security-group/disk-type/zone)
│   │   └── vlb/
│   │       └── vlb.go               # vlb resource completers (loadbalancer/certificate)
│   ├── vdbclient/
│   │   ├── client.go                # BuildClient(cmd) + user-type header
│   │   ├── query.go                 # BuildListQuery — 1-based pageNumber, flat filters
│   │   └── output.go                # Unwrap({code,message,data}) + Output/OutputWithColumns
│   ├── vlbclient/                   # VLB endpoint + URL path builders + resource completers
│   │   ├── client.go                # BuildClient / ProjectID / Output (wraps internal/cli)
│   │   ├── paths.go                 # Resolve() + every VLB URL path
│   │   ├── body.go                  # UnwrapData + shared --member fields/validation
│   │   └── complete.go              # CompleteLoadBalancerIDs, CompletePoolIDs, ...
│   ├── agentbase/                   # self-contained agentbase stack (own auth/config/client)
│   │   ├── auth/                    # OAuth2 v2 clientcredentials
│   │   ├── client/                  # bearer-token HTTP client (401 refresh + retry-once, mirrors internal/client)
│   │   ├── config/                  # ./.greennode.json loader
│   │   ├── identity/                # access (agent identities) API client + models
│   │   ├── cliinput/                # interactive prompts
│   │   ├── jsonslice/               # typed JSON slice helper
│   │   ├── tools/                   # built-in tools (browsers + code interpreters) API client + models
│   │   └── output/                  # table/json/id + color + banner
│   └── validator/validator.go       # ID format validation
├── go.mod, go.sum

scripts/
├── install.sh           # one-liner installer (macOS / Linux)
├── install.ps1          # one-liner installer (Windows PowerShell)
├── install.cmd          # one-liner installer (Windows pure-CMD, PowerShell-less)
├── uninstall.sh         # one-liner uninstaller (macOS / Linux)
├── uninstall.ps1        # one-liner uninstaller (Windows PowerShell)
├── uninstall.cmd        # one-liner uninstaller (Windows pure-CMD)
└── new-product          # scaffold a new product command

tests/
├── install.test.{sh,ps1,cmd}    # hermetic installer harnesses (run in CI)
├── uninstall.test.{sh,ps1,cmd}
├── release.test.sh              # release-artifact harness
└── vlb/                         # live E2E runbook — release gate for `grn vlb`
    ├── RUNBOOK.md               # all 38 commands, manual, ~2h, creates real LBs
    ├── env.example.sh           # copy to env.sh (gitignored); NEVER holds credentials
    └── RESULTS.template.md      # copy to RESULTS.md (gitignored), attach to the PR
```

## Code conventions

- All source code text in **English**
- Use cobra for all commands
- Internal packages in `internal/` (not importable externally)
- Commands in `cmd/` following cobra patterns
- Use `cobra.Command` with `RunE` for error handling

## GreenNode API quirks

- **IAM API uses camelCase**: `grantType`, `accessToken`, `expiresIn`
- **VLB array query filters are comma-joined** (`ids=lb-1,lb-2`), and its
  update PUTs are not partial (see `go/cmd/vlb/CLAUDE.md`)
- **`--version` conflict**: Use `--k8s-version` for Kubernetes version
- **Pagination differs per service** — check before writing a list command.
  vServer and VLB paths are project-scoped (`/v2/{projectId}/...`) and
  `client.GetAllPages` — which is VKS-shaped — must not be used for them:

  | Service | Params | First page |
  |---------|--------|------------|
  | vks | `page`, `pageSize` | `0` |
  | vserver | `page`, `size` | `1` |
  | vlb | `page`, `size` | `1` |
  | vdb | `pageNumber`, `pageSize` | `1` |
  | vdb Kafka | — | **no pagination at all** |

- **vDB wraps every response** in `{code, message, data}`, with a second `data`
  nested inside for paginated lists — except Kafka, which has no consistent
  envelope. Use `vdbclient.Unwrap`; see `go/cmd/vdb/CLAUDE.md`.
- **`client.GreennodeClient` has `Request`/`RequestRaw`** for method+params+body in
  one call, and for responses that must not be JSON-parsed. Both were added for vDB
  Kafka, whose mutating endpoints take their arguments in the query string of a
  body-less PUT and answer with an empty body. The verb helpers are still the right
  choice everywhere else.

## Adding a new command

1. Create file in `cmd/vks/<command_name>.go`
2. Define `cobra.Command` with Use, Short, RunE
3. Add flags via `cmd.Flags()`
4. Register in `cmd/vks/vks.go` init(): `VksCmd.AddCommand(newCmd)`
5. Add `validator.ValidateID()` for any ID args in URLs
6. Add `--dry-run` for create/update/delete commands
7. Add `--force` + confirmation for delete commands

## Shell completion

Static command/flag completion is automatic (cobra: `grn completion <shell>`). For flag VALUE completion:

- Enum: `cmd.RegisterFlagCompletionFunc(name, cli.FlagValues("a","b"))`
- Config-derived: `cli.FlagValuesFrom(fn func() []string)`
- API-backed: `cli.FlagFromAPI(func(ctx, cmd) ([]string,error))` — bounded timeout, fails silently
- Cross-service resource: consumer uses `cli.ResourceCompletion("<svc>:<resource>")`; the owning service registers a provider via `cli.RegisterResourceCompleter("<svc>:<resource>", ...)` (e.g. `internal/resources/vserver/`, blank-imported in `cmd/register.go`)

VKS wires its flags centrally in `cmd/vks/completion.go` `registerCompletions()`,
called from `vks.go`'s `init()`. That works because every direct subcommand of
`VksCmd` lives in a file sorted before `vks.go`, so its flags already exist —
`init()` functions run in filename order within a package. (`wait.go` sorts after,
but its flags are on *sub*subcommands, which `registerCompletions` does not walk;
`grn vks wait … --cluster-id` therefore has no value completion.)

**Prefer binding a flag to its completer in the `init()` of the file that defines
the flag** — that is what `cmd/vdb/**` does. A central binding that
runs too early fails inside `RegisterFlagCompletionFunc`, and the error is
discarded by the usual `//nolint:errcheck`, leaving completion that looks wired
but does nothing. Assert bindings with `cmd.GetFlagCompletionFunc` in a test.

Better still, assert the whole tree: `cmd/vdb/completion_test.go` walks every command
under `VdbCmd` and fails for any id/version/zone/package flag with no completer, with an
explicit exception list. It caught 11 missing bindings that per-file tests had not covered.
Note that a bound completer can still return nothing — ids that arrive as JSON numbers need
`vdbclient.ExtractIDValues`, since `cli.ExtractIDs` collects only strings — so confirm new
completers with `grn __complete …`.

## Adding a new service

1. Create `cmd/<service>/` with a parent `cobra.Command` (e.g. `VserverCmd`)
2. In the package `init()`, register it: `cli.RegisterService(VserverCmd)`
3. Blank-import the package in `cmd/register.go`: `_ "github.com/greennodehub/greennode-cli/cmd/<service>"`
4. Build clients with `cli.NewClient(cmd, "<service>")`; print with `cli.Output(cmd, data)`
5. Add `<service>_endpoint` for each region in `internal/config/config.go` REGIONS
6. root.go needs no change — it mounts everything in the registry

## Security rules

- **Credential masking**: `configure list` and `configure get` mask client_id/client_secret (last 4 chars only)
- **Credential env vars supported**: `GRN_CLIENT_ID`/`GRN_CLIENT_SECRET` override credentials file (highest priority)
- **Input validation**: All cluster-id/nodegroup-id validated via `validator.ValidateID()` before URLs
- **SSL default on**: `--no-verify-ssl` prints warning to stderr
- **Tokens in memory only**: Never written to disk or logged
- **File permissions**: Credentials file created with 0600, directory 0700

## Building

```bash
cd go
CGO_ENABLED=0 go build -o grn .

# Build (agentbase is in the default binary now — no special build tag needed):
CGO_ENABLED=0 go build -o grn .

# Cross-compile
GOOS=linux GOARCH=amd64 go build -o grn-linux-amd64 .
GOOS=darwin GOARCH=arm64 go build -o grn-darwin-arm64 .
GOOS=windows GOARCH=amd64 go build -o grn-windows-amd64.exe .
```

## Installation one-liners

- **macOS / Linux:** `curl -fsSL https://raw.githubusercontent.com/GreenNodeHub/greennode-cli/main/scripts/install.sh | bash`
- **Windows (PowerShell):** `irm https://raw.githubusercontent.com/GreenNodeHub/greennode-cli/main/scripts/install.ps1 | iex`
- **Windows (CMD, no PowerShell):** `curl -fsSL https://raw.githubusercontent.com/GreenNodeHub/greennode-cli/main/scripts/install.cmd -o install.cmd && install.cmd && del install.cmd`

Installers resolve the latest release tag via GitHub's `/releases/latest` 302, download the versioned binary (`grn-<plat>-v<ver>`) + a GNU-format `SHA256SUMS`, verify SHA-256, and install user-locally (`~/.local/bin/grn` / `%LOCALAPPDATA%\greennode\bin\grn.exe`, no sudo). Honors `GRN_INSTALL_BASE_URL` (self-host/mirror) and `GRN_INSTALL_TAG` (pin a version; used by tests).

### Uninstall one-liners

- **macOS / Linux:** `curl -fsSL https://raw.githubusercontent.com/GreenNodeHub/greennode-cli/main/scripts/uninstall.sh | bash`
- **Windows (PowerShell):** `irm https://raw.githubusercontent.com/GreenNodeHub/greennode-cli/main/scripts/uninstall.ps1 | iex`
- **Windows (CMD, no PowerShell):** `curl -fsSL https://raw.githubusercontent.com/GreenNodeHub/greennode-cli/main/scripts/uninstall.cmd -o uninstall.cmd && uninstall.cmd && del uninstall.cmd`

Removes the binary + PATH entry the installer added. Pass `--purge` (`-Purge` in PowerShell) to also remove config + credentials (`~/.greennode/` / `%USERPROFILE%\.greennode\`).

## Release artifacts

Each release (tag `vX.Y.Z`) attaches:
- 6 platform binaries: `grn-{linux,linux,darwin,darwin,windows,windows}-{amd64,arm64,amd64,arm64,amd64,arm64}-v<ver>[.exe]`
- `SHA256SUMS`: GNU `sha256sum` format (one line per binary), generated by `release.yml`'s `Generate SHA256SUMS` step.

## Git workflow

- **Do not auto commit/push** — only change source code, user will ask for commit/push
- **Main branch is protected** — must use PR
- **Versioning/CHANGELOG are automated by release-please** — never edit the version
  (`go/cmd/root.go`) or `CHANGELOG.md` by hand
- **PR titles are Conventional Commits** (`feat:`/`fix:`/`feat!:`) — PRs are squash-merged,
  so the title becomes the release commit release-please reads
- **Release**: merge the `chore: release main` PR → tags `vX.Y.Z` + GitHub Release + binaries
- **Release binaries are version-named** (`grn-<plat>-vX.Y.Z[.exe]`) and accompanied by a `SHA256SUMS` file (GNU format) — the `scripts/install.*` installers resolve the latest tag, download the versioned binary + checksums, and verify SHA-256 before installing.
- **Pre-release smoke checklist:** see `RELEASING.md` (run the one-liners against the real tagged release before announcing).

## Documentation update rule

**After ANY change to business logic, security, configuration, or commands:**

1. Review ALL docs below and update what's affected
2. If unsure whether a doc needs updating, read it and check

**Docs to check:**

- `docs/commands/<service>/` (GitHub Pages) — add/update the command reference page, check that service's `index.md` table (`vks/` is one page per command; `vserver/` and `vlb/` are one page per noun group)
- `mkdocs.yml` — add nav entry for any new command page
- `README.md`
- `CLAUDE.md`
- `CONTRIBUTING.md`
- `docs/development/contributing.md` and `docs/development/architecture.md` (adding services/commands)

> Note: `docs/superpowers/` (design specs/plans) is local-only and git-ignored —
> never commit it to this public repo.

**Examples:**
- Added a command → create `docs/commands/vks/<command>.md` + add to `docs/commands/vks/index.md` table + add to `mkdocs.yml` nav
- Removed a command → delete doc page + remove from `index.md` + remove from `mkdocs.yml`
- Changed flags or output → update the command's doc page
- Changed auth/credentials → update README config section + CLAUDE.md security rules
- Changed project structure → update README structure + CLAUDE.md repository structure

Code without docs is not done.

## Key files

| File | Purpose |
|------|---------|
| `cmd/root.go` | Root command, global flags, --version |
| `cmd/vks/helpers.go` | Client creation, output formatting, label/taint parsing |
| `cmd/vlb/CLAUDE.md` | VLB product notes — paging, envelopes, non-partial PUTs |
| `internal/vlbclient/paths.go` | Resolve(cmd) + every VLB URL path (single place IDs enter a URL) |
| `internal/cli/waiter.go` | RunWaiter — shared waiter loop (exit 255 on failure, AWS convention) |
| `internal/config/config.go` | Config loading from ~/.greennode/, REGIONS map |
| `internal/vdbclient/` | vDB client + error enrichment, envelope unwrap, 1-based list query, ID guard, action/resize bodies, security-rule parsing, dry-run preview |
| `go/cmd/vdb/CLAUDE.md` | vDB API quirks — read before touching `grn vdb` |
| `internal/config/writer.go` | INI file writer with 0600 perms |
| `internal/auth/token.go` | TokenManager — OAuth2 with IAM (camelCase) |
| `internal/client/client.go` | HTTP client with retry (3x backoff) + 401 refresh |
| `internal/formatter/formatter.go` | JSON/Table/Text + JMESPath |
| `internal/validator/validator.go` | ID format validation |
| `scripts/install.sh` | One-liner installer: macOS/Linux (`curl \| bash`) |
| `scripts/install.ps1` | One-liner installer: Windows PowerShell (`irm \| iex`) |
| `scripts/install.cmd` | One-liner installer: Windows pure-CMD fallback |
| `scripts/uninstall.sh` | One-liner uninstaller: macOS/Linux |
| `scripts/uninstall.ps1` | One-liner uninstaller: Windows PowerShell |
| `scripts/uninstall.cmd` | One-liner uninstaller: Windows pure-CMD fallback |
