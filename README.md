# Local PC → AWS Terraform Test Agent — Procedure

A concrete step-by-step procedure (절차서) web app for running a local-PC → AWS Terraform test agent on an M1 16GB MacBook: a local model (`gemma4:12b` or `qwen3.5:9b` via Ollama) inside the Domyn Agents harness, with a human approval gate before anything touches AWS. Single self-contained `index.html` — no build step, no backend. English default with a Korean toggle.

## The three stages

1. **Code + local static verification** — the agent writes `.tf` files and auto-fixes in a loop (`terraform fmt` → `validate` → `tflint`/`checkov` → `terraform test` with `mock_provider`) inside the Domyn Docker container. No AWS permissions.
2. **Plan review + approval gate** — `terraform plan -out=tfplan`, human review (0.0.0.0/0, instance size, public IP, IAM wildcards, cost, destroy path), per-command approval discipline plus a `pre_tool_approval` deny hook.
3. **AWS apply + verification** — short-lived STS token (15–30 min, minimal IAM role), human-run `terraform apply tfplan`, verify with `terraform test` / `aws cli` / `curl`, then human-run `terraform destroy` and confirm empty state.

## Plan corrections (vs. the original sketch)

Research on 2026-12-11 changed three assumptions: (1) a Domyn tool hook cannot stop a call, so the gate is approval discipline + a `pre_tool_approval` hook that denies apply/destroy outright — apply is a human-run step; (2) the Domyn container ships no terraform and no Docker socket, so static tools are pinned binaries in `workspace/bin` plus `pip install checkov`; (3) LocalStack's unified image has required an auth token since March 2026 and the agent container cannot reach host localhost, so the in-agent local loop is `terraform test` with `mock_provider`, with LocalStack demoted to a host-side human-run option.

## Verified vs. confirm-on-first-run

Verified (2026-12-11, sources in the app footer): Domyn install commands, project isolation, container contents and mounts, `backend: docker` behavior, `isolate_environment`/`allowed_env`, `allowed_network: public` semantics, approval scopes and check order, hook verdict API, model tags/sizes, LocalStack token change, Terraform MCP deployment shape, STS duration bounds.

Confirm on first run: hook attachment to the shell tool in your config (the app includes a fire test: `echo terraform apply` must be denied), the exact Ollama URL form in the wizard (check via `/config`), exact `config.yaml` key nesting, and model RAM figures (estimates).

## 빠른 시작

`index.html`을 브라우저에서 열면 됩니다. 상단 버튼으로 한국어 전환이 되고, 마지막 섹션의 최종 체크리스트는 이 브라우저에 저장됩니다. 핵심만 요약하면: Docker Desktop 실행 → `ollama pull gemma4:12b`(전체 태그 필수) + 64K 컨텍스트 → Domyn 설치 → `domyn setup --project tf-agent` → 배너가 `tools: docker`인지 확인 → 훅 발화 테스트 → 1단계 정적 루프 → plan 직접 검토 → STS 임시 토큰으로 3단계, apply/destroy는 직접 실행.

## Sources

- PyPI — domyn: https://pypi.org/project/domyn/0.5.5a2/
- Domyn Agents docs (hooks, approvals, configuration, tools-and-approvals, YAML schema): https://github.com/DomynAI/domyn-agents
- HashiCorp Terraform MCP server (local): https://developer.hashicorp.com/terraform/mcp-server/deploy/local
