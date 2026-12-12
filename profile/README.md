# jpe-siem-observability 👀

**We watch the watchers.** Grafana dashboards, Prometheus rules, and
wall-display feeds.

<p align="center">
  <a href="https://docs.jacobpevans.com"><img src="https://img.shields.io/badge/docs-docs.jacobpevans.com-4FB3A9?style=flat-square" alt="Documentation" /></a>
  <a href="https://www.apache.org/licenses/LICENSE-2.0"><img src="https://img.shields.io/badge/license-Apache--2.0-2F7E78?style=flat-square" alt="Apache-2.0" /></a>
  <a href="https://www.conventionalcommits.org"><img src="https://img.shields.io/badge/commits-Conventional-E06B4A?style=flat-square" alt="Conventional Commits" /></a>
</p>

## What lives here

- Dashboards and display feeds:
[`Grafana`](https://github.com/jpe-siem-observability/grafana-dashboards) and
[`wall feed`](https://github.com/jpe-siem-observability/homelab-wall-feed).

- Recording and alerting rules:
  [`rules`](https://github.com/jpe-siem-observability/prometheus-homelab-rules).

The full table below is regenerated every week from each repository's own
description and topics, so it never goes stale. (It also never takes a day
off.)

<!-- org-index:start -->
## Repositories

### homelab

| Repository | Description |
| --- | --- |
| [homelab-wall-feed](https://github.com/jpe-siem-observability/homelab-wall-feed) | Read-only gateway: serves observability data to a homelab dashboard. |
| [prometheus-homelab-rules](https://github.com/jpe-siem-observability/prometheus-homelab-rules) | Prometheus rules: record metrics and alert on conditions across homelab services. |

### Other

| Repository | Description |
| --- | --- |
| [grafana-dashboards](https://github.com/jpe-siem-observability/grafana-dashboards) | Grafana-native dashboard JSON for the homelab Grafana stack |

## Archived repositories (0)

_No archived repositories._ <!-- org-index:end -->

## How to use it

Import dashboards or load rule files by following the instructions in each
repository’s README.

Every repository releases with
[release-please](https://github.com/googleapis/release-please). Pin the moving
major tag `v0` to get fixes and features as they land; pin an exact `vX.Y.Z`
tag when you need the same bytes forever.

## Contributing

Issues and pull requests are welcome. Use
[Conventional Commits](https://www.conventionalcommits.org), sign your
commits, and let CI finish before asking for review: every pull request is
linted, tested and reviewed by more than one model before a human signs off.
Found a security problem? Follow
[`SECURITY.md`](https://github.com/JacobPEvans/.github/blob/main/SECURITY.md)
instead of opening an issue.

## The family 👪

| Organization | What it holds |
| --- | --- |
| [JacobPEvans](https://github.com/JacobPEvans) | The front door: shared workflows, org defaults, docs. Commit on in. |
| [JacobPEvans-ai](https://github.com/JacobPEvans-ai) | AI coding-agent tooling, plugins and evals. The robots' workshop. |
| [jpe-ansible](https://github.com/jpe-ansible) | Ansible collections. Playbooks, not play-by-ear. |
| [jpe-opentofu](https://github.com/jpe-opentofu) | OpenTofu and Terraform modules and stacks. Plan twice, apply once. |
| [jpe-nix](https://github.com/jpe-nix) | Composable Nix flakes. Upstream defaults, your choices. |
| [jpe-splunk](https://github.com/jpe-splunk) | Splunk apps and configuration. A well-organized dump. |
| [jpe-cribl](https://github.com/jpe-cribl) | Cribl Stream and Edge packs. Nobody gets Cribl'd. |
| [jpe-siem-observability](https://github.com/jpe-siem-observability) | Dashboards, alert rules and wall displays. We watch the watchers. |
| [jpe-openbao-plugin-secrets](https://github.com/jpe-openbao-plugin-secrets) | OpenBao secrets-engine plugins. Keeping secrets is our Bao-nus. |

Architecture, decisions and how the pieces connect:
[docs.jacobpevans.com](https://docs.jacobpevans.com).

## License

[Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) unless a repository
says otherwise.
