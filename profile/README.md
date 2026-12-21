# FlowAxis

**Modular by design. Declarative by default.**

FlowAxis is an open-source software delivery platform under development. It aims to provide reusable GitHub Actions workflows across organizations, languages and cloud providers through a declarative `pipeline.yaml` contract.

## Architecture

| Layer | Repositories |
| --- | --- |
| Orchestration | [core](https://github.com/flowaxis-dev/core) |
| Language runtimes | [Go](https://github.com/flowaxis-dev/runtime-go), [Python](https://github.com/flowaxis-dev/runtime-python), [Node.js](https://github.com/flowaxis-dev/runtime-node), [Java](https://github.com/flowaxis-dev/runtime-java), [.NET](https://github.com/flowaxis-dev/runtime-dotnet), [Rust](https://github.com/flowaxis-dev/runtime-rust) |
| Cloud | [AWS](https://github.com/flowaxis-dev/cloud-aws), [Azure](https://github.com/flowaxis-dev/cloud-azure), [GCP](https://github.com/flowaxis-dev/cloud-gcp) |
| Infrastructure | [OpenTofu](https://github.com/flowaxis-dev/iac-opentofu), [Terraform](https://github.com/flowaxis-dev/iac-terraform) |
| Bootstrap | [bootstrap](https://github.com/flowaxis-dev/bootstrap) |

## Delivery model

- Feature: validate source, build, test, optionally build a container, validate IaC, and open a release PR.
- Release: deploy to optional homologation, then open a production PR.
- Main: deploy to production and tag successful releases.

The first milestone targets Go, AWS and OpenTofu. Other adapters are planned. No production-ready `v1` release is claimed yet.

See the [core repository](https://github.com/flowaxis-dev/core) for architecture and roadmap. Contributions are subject to repository rules and the security policy. Apache-2.0.
