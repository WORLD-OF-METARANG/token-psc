# GEMINI.md — Canonical AI Agent & Gemini CLI Context (`WORLD-OF-METARANG/token-psc`)

> **Audit Baseline:** `AUDIT-v2026.12.19-R3` · **Baseline SHA:** `60164d31087a9c49d3248d5874251ced2559107b` (`origin/main`)  
> **4D Taxonomy:** `REPO-031` · `blockchain-cryptography` · `OnChain-Web3-Arbitrum` · `Tier-0-Constitutional` · Readiness `83%`

## 1. Repository Role, Stack & Cross-Repo Topology
- **Repository:** `WORLD-OF-METARANG/token-psc` (`Metaverse-Rang-PSC-Governance-Coin`, `AGPL-3.0-only (root LICENSE; .sol headers declare MIT)`)
- **Primary Stack:** Solidity ^0.8.20 (OpenZeppelin v5 ERC20, ERC20Burnable, ERC20Permit, AccessControl, ReentrancyGuard, SafeERC20, MerkleProof) + Foundry (`foundry.toml`)
- **Footprint:** `22` tracked files, `652` non-test code LOC, `30` exported symbols, `1` test files (1 Foundry test file (`src/testPSC.t.sol`, `10` `test_*` functions, `335` LOC) is currently UNCOMPILABLE on `origin/main` because it resides in `src/` with broken `../src/contracts/*.sol` import paths and uninitialized git submodules (`lib/forge-std`, `lib/openzeppelin-contracts`); static Solidity, Trail of Bits `sharp-edges`/`insecure-defaults`, and ABI parity audits executed across all 4 production contracts (`652` LOC).).
- **Web3 / Arbitrum One Posture:** `REQUIRES_HIGH_SECURITY_AND_ABI_REMEDIATION` — Core 200M PSC cap and 10% exponential decay math match charter ratios, but 3 HIGH smart-contract/sharp-edges defects, broken Foundry test imports, missing Arbitrum 42161 config, and 0/21 ABI parity in blockchain-abi block mainnet deployment.
- **Key Entrypoints:** `src/ParadiseSupplyChain.sol`, `src/PSCTreasury.sol`, `src/SupplyChainModule.sol`, `src/MerkleAirdrop.sol`, `src/testPSC.t.sol`, `foundry.toml`, `.github/workflows/metarang-core.yml`
- **Atomic-Lock Peers:** `blockchain-abi`, `defi-uniswap-liquidity`, `shared-contracts`, `shared-sdk`, `ci-actions`
- **Mapped Bale Working Group:** `repo:token-psc (team_chat_id: 5502951929, github-bale-router/kv-seed.json)`

## 2. Active Security, `sharp-edges`, `insecure-defaults` & CI Guardrails (Do Not Regress)
- **`SEC-PSC-01` (HIGH) — `src/PSCTreasury.sol:171-175; src/MerkleAirdrop.sol:86-88`:** Both `PSCTreasury.initialize()` (lines 171-175) and `MerkleAirdrop.initializeAirdrop()` (lines 86-88) call `_grantRole(DEFAULT_ADMIN_ROLE, timelock)` and immediately call `_revokeRole(DEFAULT_ADMIN_ROLE, msg.sender)`. If `timelock == msg.sender`, `DEFAULT_ADMIN_ROLE` is permanently revoked from the only administrator (irrecoverable lockout). Neither function validates `timelock.code.length > 0`, allowing an EOA to control `updateWallets()`, `rescueTokens()`, and `executeClawback()` without a real TimelockController.
- **`SEC-PSC-02` (HIGH) — `src/ParadiseSupplyChain.sol:32,39-52; src/PSCTreasury.sol:139,210-253`:** `PSCToken` mints all `200,000,000 * 1e18` PSC to deployer EOA; `setTreasury()` checks only `balance == 0` instead of `balance == TOTAL_SUPPLY`, while `PSCTreasury.initialize()` enforces strict equality `balanceOf(address(this)) != TOTAL_SUPPLY_CAP`, so any 1-wei transfer/burn or premature fee transfer bricks initialization forever. `initialize()` also omits `block.timestamp >= INITIAL_RELEASE_DATE` (allowing early release of 20M PSC before Nov 6, 2027), and `releaseAnnual()` omits `if (annualAmount == 0) revert` when `currentBalance < 10`.
- **`SEC-PSC-03` (HIGH) — `src/SupplyChainModule.sol:62-88; blockchain-abi/PSC_ABI.json.txt`:** `SupplyChainModule.processFee()` and `processFeeWithPermit()` allow `OPERATOR_ROLE` to pull any pre-approved PSC balance from `payer` (burning 10%, sending 90% to Treasury), and the `catch` fallback silently proceeds on invalid/expired permit signatures whenever allowance suffices — creating catastrophic blast radius if users grant unlimited approvals and an operator key leaks. Additionally, `blockchain-abi/dist/abis/PSCToken.abi.json` is actually a `StepVestingWallet` ABI (`0/21` overlap with `PSCToken`), and `PSCTreasury`/`SupplyChainModule`/`MerkleAirdrop` have zero ABIs.
- **`SEC-PSC-04` (MEDIUM) — `src/testPSC.t.sol:5-8; .env.example:2-7; package.json.json:1-5; .github/workflows/metarang-core.yml:34`:** `src/testPSC.t.sol` sits in `src/` with nonexistent `../src/contracts/*.sol` imports and empty submodules (`lib/forge-std`, `lib/openzeppelin-contracts`); `.env.example` configures Ethereum Mainnet/Sepolia instead of Arbitrum One (`42161`); `package.json.json` has a double extension pointing to deleted scripts; all 4 `.sol` files have `CRLF` (`\r\n`) and `SPDX-License-Identifier: MIT` vs root `AGPL-3.0`; and `.github/workflows/metarang-core.yml:34` sets `ai-spec-gate.needs: [governance]` instead of `[governance, security-gate]`.

## 3. Mandatory Verification & Issue-First Governance Workflow
- **No Direct Main Commits:** Every change requires an approved `WORLD-OF-METARANG/task-hub` `Task-UID`, DCO sign-off (`git commit -s`), valid `Citizen-ID` (`HM-\d{4,10}`), and `Closes WORLD-OF-METARANG/token-psc#<issue>` in the 4-section bilingual PR template.
- **Mandatory Local Verification Commands:**
  ```bash
python3 -c "import pathlib; fs=sorted(pathlib.Path('src').glob('*.sol')); print(len(fs), [f.name for f in fs])"
grep -n 'TOTAL_SUPPLY\|ANNUAL_RELEASE_BPS\|INITIAL_RELEASE_DATE' src/ParadiseSupplyChain.sol src/PSCTreasury.sol
git status -sb
  ```
- **Zero-Override Invariants:** Enforce strict `LF` line endings, 40-char Commit SHA pinning for third-party GitHub Actions, sequential AI queueing (`ai-spec-gate.needs: [governance, security-gate]`), zero hardcoded private keys/RPC secrets, and zero inline scanner bypass directives.
- **7-Language Parity & Task Handoff:** Keep root `README.md` synchronized with `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md` (`dir="rtl"` for `fa`/`ar`, `dir="ltr"` for others) and record every deliverable in bilingual `docs/tasks/<TASK-UID>/README.md`.

## 4. Autonomous Gemini CLI & Edge MCP Tooling
- Inspect `code-graph/snapshots/repos/token-psc.symbols.json` and query `get_repo_evidence_pack("token-psc")` on `audit-engine/mcp/polyrepo-stdio-server.mjs` or `dev_get_repo_topology_impact` on `ai-mcp-server` (`/mcp/dev`) before changing any Solidity interface, tokenomics constant, Uniswap V3 pool parameter, or Arbitrum ABI.

---

<!-- METARANG-GOV-GRAPH:START -->
## Live Governance Graph & Agent Preflight (`v2.3.0`)
- **Preflight CLI:** `python3 ../task-hub/scripts/metarang_preflight.py --repos token-psc --format markdown --live-leases`
- **Edge MCP Tool:** `metarang_get_live_governance_context({ "repos": ["token-psc"] })`
- **Living Constitution:** [`governance-constitution.json`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json) (`v2.3.0` · `AE-MOD-01`, `AE-HC-02`, `GOV-STAGE-11`, `GOV-RCA-12`)
- **GOV-STAGE-11 Branch Rule:** Non-Dokploy repository (`dokploy_stage_enabled: false`): open DCO-signed PRs directly against `main` with `ci-actions@v2` gates.
- **Upstream Providers:** `ci-actions` · **Downstream `LOCKSTEP` Consumers:** `contracts-citizen-levels`
- **Cataloged `ALG-*` Guards (`CG-ALGO-01`):** `ALG-TOK-01`, `ALG-TOK-02` ([registry](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json))
- **Local Verification Commands:** `forge test -vvv`
- **Master Google Sheet (10 Live Commenter Tabs):** [Discussions_Queue](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [Repo_Registry](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [Issues_Queue](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [Dashboard_Summary](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [Repo_Readmes_Master](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [Org_Audit_Snapshots](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [Contributors_Master](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [Forensic_Bugs_Tracker](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [Historical_Tasks_Catalog](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [Core_Algorithms_Registry](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
