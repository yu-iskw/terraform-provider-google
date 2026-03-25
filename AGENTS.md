# AGENTS.md

## Cursor Cloud specific instructions

This is `terraform-provider-google`, the official Terraform provider for Google Cloud Platform, written in Go 1.24.

### Key commands

All standard dev commands are in `GNUmakefile`:

| Task | Command |
|---|---|
| Build | `make build` (runs lint then `go install`) |
| Lint | `make lint` (runs `gofmtcheck.sh` + `go vet`) |
| Format | `make fmt` |
| Unit tests | `make test` (lint + tests) or `make testnolint` |
| Acceptance tests | `make testacc` (requires GCP credentials + `TF_ACC=1`) |

### Caveats

- **Full test suite is very large** (~172 service packages). Running `go test ./google/...` with a short timeout will time out. For targeted testing, run individual packages: `go test -timeout=60s ./google/services/<service>/ -count=1`.
- **Acceptance tests require real GCP credentials** and will provision/destroy actual cloud resources. Do not run `make testacc` without GCP auth configured.
- **The provider binary is ~180MB** and is installed to `$(go env GOPATH)/bin/terraform-provider-google`.
- **To test the built binary with Terraform**, install Terraform CLI and copy the binary to `~/.terraform.d/plugins/registry.terraform.io/hashicorp/google/<version>/linux_amd64/terraform-provider-google_v<version>`. Then use a matching `required_providers` version constraint and run `terraform init`.
- **This repo is auto-generated** from [magic-modules](https://github.com/GoogleCloudPlatform/magic-modules). Direct code changes here may be overwritten.
