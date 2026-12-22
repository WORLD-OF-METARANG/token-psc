<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 0ec59401b033 -->
<div dir="ltr" lang="tr-TR" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / token-psc" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/token-psc" />
  <meta itemprop="programmingLanguage" content="Solidity ^0.8.20 (OpenZeppelin v5 ERC20, ERC20Burnable, ERC20Permit, AccessControl, ReentrancyGuard, SafeERC20, MerkleProof), Foundry" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="tr-TR" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**Resmi Diller (7/7):** [English](https://github.com/WORLD-OF-METARANG/token-psc/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/token-psc/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/token-psc/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/token-psc/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/token-psc/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/token-psc/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/token-psc/blob/main/docs/i18n/README.ja.md)
> **Governance Role (`blockchain-cryptography` · `REPO-031`):** **MetaRang Evreni (WORLD-OF-METARANG)** için Arbitrum One (`chainId: 42161`) hedefli temel ERC-20 ekonomik token paketi (`REPO-031`, `Paradise Supply Chain` / `PSC`). `PSCToken` (`ERC20`, `ERC20Burnable`, `ERC20Permit`) içinde sabit `200,000,000 * 1e18` arz tavanı, `PSCTreasury` içinde 1. Yıl `20,000,000` PSC dağıtımı ve Kasım 2028'den itibaren kalan bakiyenin yıllık `%10` üstel azalan emisyonu (`180M -> 162M -> 145.8M`), `SupplyChainModule` içinde `%10` yakım / `%90` hazine ücret yönlendiricisi ve `MerkleAirdrop` (90 gün talep, 60 gün kilit, 365 gün doğrusal hakediş) uygular. `sharp-edges`/`insecure-defaults` denetimi 3 `HIGH` (`timelock == msg.sender` yönetici kilitlenmesi, `initialize()` kesin bakiye ve başlangıç tarihi eksikliği, sınırsız `OPERATOR_ROLE` yetki çekimi + `blockchain-abi` ile `0/21` ABI uyuşmazlığı) ve 1 `MEDIUM` bulgu doğruladı.
<!-- METARANG-7LANG-HEADER-END -->

# `WORLD-OF-METARANG / token-psc` (Paradise Supply Chain ERC-20 Token, %10 Azalan Hazine, Ücret Yakım Modülü ve Merkle Airdrop)

**MetaRang Evreni (WORLD-OF-METARANG)** için Arbitrum One (`chainId: 42161`) hedefli temel ERC-20 ekonomik token paketi (`REPO-031`, `Paradise Supply Chain` / `PSC`). `PSCToken` (`ERC20`, `ERC20Burnable`, `ERC20Permit`) içinde sabit `200,000,000 * 1e18` arz tavanı, `PSCTreasury` içinde 1. Yıl `20,000,000` PSC dağıtımı ve Kasım 2028'den itibaren kalan bakiyenin yıllık `%10` üstel azalan emisyonu (`180M -> 162M -> 145.8M`), `SupplyChainModule` içinde `%10` yakım / `%90` hazine ücret yönlendiricisi ve `MerkleAirdrop` (90 gün talep, 60 gün kilit, 365 gün doğrusal hakediş) uygular. `sharp-edges`/`insecure-defaults` denetimi 3 `HIGH` (`timelock == msg.sender` yönetici kilitlenmesi, `initialize()` kesin bakiye ve başlangıç tarihi eksikliği, sınırsız `OPERATOR_ROLE` yetki çekimi + `blockchain-abi` ile `0/21` ABI uyuşmazlığı) ve 1 `MEDIUM` bulgu doğruladı.

> **Güvenlik ve Açık Depo Bildirimi:** Özel anahtarları, kurtarma ifadelerini, üretim RPC anahtarlarını, `.env` gizli bilgilerini veya şifrelenmemiş kimlik bilgilerini asla herkese açık dallara, issue'lara veya Pull Request'lere göndermeyin. Akıllı sözleşme veya DeFi açıklarını `SECURITY.md` uyarınca gizli olarak bildirin.

---

## 1. Mimari Rol ve 4B Yönetişim Taksonomisi (4D Taxonomy)

**MetaRang Evreni (WORLD-OF-METARANG)** için Arbitrum One (`chainId: 42161`) hedefli temel ERC-20 ekonomik token paketi (`REPO-031`, `Paradise Supply Chain` / `PSC`). `PSCToken` (`ERC20`, `ERC20Burnable`, `ERC20Permit`) içinde sabit `200,000,000 * 1e18` arz tavanı, `PSCTreasury` içinde 1. Yıl `20,000,000` PSC dağıtımı ve Kasım 2028'den itibaren kalan bakiyenin yıllık `%10` üstel azalan emisyonu (`180M -> 162M -> 145.8M`), `SupplyChainModule` içinde `%10` yakım / `%90` hazine ücret yönlendiricisi ve `MerkleAirdrop` (90 gün talep, 60 gün kilit, 365 gün doğrusal hakediş) uygular. `sharp-edges`/`insecure-defaults` denetimi 3 `HIGH` (`timelock == msg.sender` yönetici kilitlenmesi, `initialize()` kesin bakiye ve başlangıç tarihi eksikliği, sınırsız `OPERATOR_ROLE` yetki çekimi + `blockchain-abi` ile `0/21` ABI uyuşmazlığı) ve 1 `MEDIUM` bulgu doğruladı.

| Yönetişim Boyutu | Doğrulanmış Kaynak Kod Değeri | Resmi Referans |
| :--- | :--- | :--- |
| **Repository ID & Package** | `REPO-031` · `WORLD-OF-METARANG/token-psc` · `Metaverse-Rang-PSC-Governance-Coin` (v`1.0.0`) | `audit-engine/catalog/index-40-repos.json` |
| **Dimension 1 — Science Branch** | `blockchain-cryptography` (Web3, Tokenomics, DeFi & Arbitrum ABI) | `audit-engine/catalog/index-40-repos.json` |
| **Dimension 2 — Execution Plane** | OnChain-Web3-Arbitrum (`arbitrum-one-smart-contract`) | `repo-topology/topology/repos.json` |
| **Dimension 3 — Criticality Tier** | `Tier-0-Constitutional` | `executive-specs/architecture/org-40-taxonomy.json` |
| **Dimension 4 — Audit Version & Readiness** | `AUDIT-v2026.12.19-R3` · **`83%`** | `audit-engine` Forensic Vault |
| **Baseline Commit SHA (`origin/main`)** | `60164d31087a9c49d3248d5874251ced2559107b` | `git rev-parse origin/main` |
| **Codebase Footprint** | `22` tracked files · `4` production `.sol` contracts (`652` code LOC) · `1` Foundry test file (`335` test LOC, `10` cases — uncompilable import paths) · `30` indexed symbols | Direct AST & Git scan of `origin/main` |
| **Web3 & ABI Audit Posture** | `REQUIRES_HIGH_SECURITY_AND_ABI_REMEDIATION` · `200,000,000` PSC fixed cap · `10%` annual exponential decay · `0/21` ABI overlap with `blockchain-abi` | `audit-engine` Stage `stage8a-web3` |
| **License & Ownership** | `AGPL-3.0-only` (root `LICENSE`; `.sol` headers declare `MIT`) · CODEOWNER `@hosseinqadiri` | `LICENSE`, `.github/CODEOWNERS` |
| **Atomic-Lock Peers** | `blockchain-abi`, `defi-uniswap-liquidity`, `shared-contracts`, `shared-sdk`, `ci-actions` | Cross-repo dependency mesh |
| **Primary Domains & Bale Group** | `metarang.com`, `arbiscan.io (Arbitrum One 42161)` · `repo:token-psc` (`team_chat_id: 5502951929`) | `github-bale-router/kv-seed.json` |

---

## 2. Depolar Arası Mimari ve Arbitrum One (`42161`) Topolojisi

### 2.1 Depolar Arası Bağımlılık ve Etki Yarıçapı Akış Şeması

```mermaid
flowchart LR
    DEP["Deployer EOA"] -->|"constructor: mint 200M PSC + setTreasury() [SEC-PSC-02]"| PSC["PSCToken (ERC20 + Burnable + Permit)"]
    PSC -->|"One-time 200M PSC transfer"| TR["PSCTreasury (AccessControl + ReentrancyGuard)"]
    TR -->|"Year-1: 4M PSC (2% IPO)"| DEFI["defi-uniswap-liquidity (4M PSC : 3.0 ETH)"]
    TR -->|"Year-1: 4M PSC"| AIR["MerkleAirdrop (90d claim / 60d cliff / 365d vest)"]
    TR -->|"Year-1: 12M PSC (2M Team, 8M Founders, 2M Consultant)"| STAKE["Core Stakeholder Wallets"]
    TR -->|"Year 2+ (Nov 2028): 10% Annual Decay (10/40/10/40)"| ANNUAL["Dev 10% · Founders 40% · Cons 10% · Public 40%"]
    SCM["SupplyChainModule (OPERATOR_ROLE)"] -->|"10% burn() / 90% recycle to Treasury [SEC-PSC-03]"| TR
    PSC -.->|"0/21 ABI Mismatch [SEC-PSC-03 / SEC-ABI-01]"| ABI["blockchain-abi (PSC_ABI.json.txt = StepVestingWallet)"]
```

### 2.2 Zincir Üstü Yürütme, Saklama ve ABI Doğrulama Sırası

```mermaid
sequenceDiagram
    participant Dep as Deployer / Timelock
    participant Token as PSCToken (200M Cap)
    participant Treas as PSCTreasury
    participant Mod as SupplyChainModule
    participant Air as MerkleAirdrop
    Dep->>Token: deploy() -> mint 200,000,000 * 1e18 PSC to deployer
    Dep->>Token: setTreasury(address(PSCTreasury)) [one-time]
    Token->>Treas: transfer(200,000,000 PSC)
    Dep->>Treas: initialize(timelock, airdrop, teamWallets[58], teamAmounts)
    Treas->>Air: safeTransfer(4,000,000 PSC)
    Note over Treas: 180,000,000 PSC remains -> Year 2 (Nov 2028): 18M, Year 3: 16.2M, Year 4: 14.58M
    Dep->>Mod: processFeeWithPermit(payer, amount, deadline, v, r, s)
    Mod->>Token: burn(10%) & safeTransfer(PSCTreasury, 90%)
```

---

## 3. Kod Tabanı Anatomisi ve Tam Dışa Aktarılan Semboller Matrisi

### 3.1 Doğrulanmış Depo Dizin Yapısı

```text
token-psc/
├── .github/
│   ├── CODEOWNERS                      # Canonical @hosseinqadiri ownership
│   └── workflows/metarang-core.yml     # ci-actions@v2 caller (ai-spec-gate.needs drift -> SEC-PSC-04)
├── src/
│   ├── ParadiseSupplyChain.sol         # PSCToken (60 LOC, CRLF): ERC20 + ERC20Burnable + ERC20Permit, 200M cap
│   ├── PSCTreasury.sol                 # PSCTreasury (277 LOC, CRLF): Year-1 20M + 10% annual decay (Nov 2028)
│   ├── SupplyChainModule.sol           # SupplyChainModule (119 LOC, CRLF): 10% burn / 90% Treasury fee module
│   ├── MerkleAirdrop.sol               # MerkleAirdrop (196 LOC, CRLF): 90d claim, 60d cliff, 365d vest, 180d clawback
│   ├── testPSC.t.sol                   # Foundry tests (335 LOC, 10 cases — broken ../src/contracts/* imports)
│   └── foundry_unit_tests.md           # Legacy unit test documentation
├── lib/
│   ├── forge-std/                      # Empty uninitialized submodule
│   └── openzeppelin-contracts/         # Empty uninitialized submodule
├── foundry.toml                        # src="src", out="out", libs=["lib"]
├── .env.example                        # Legacy ETH Mainnet/Sepolia RPCs (missing Arbitrum 42161 -> SEC-PSC-04)
├── package.json.json                   # Broken double-extension file referencing deleted scripts -> SEC-PSC-04
├── LICENSE                             # GNU AGPL-3.0-only (conflicts with MIT SPDX headers)
└── README.md                           # 7-language synchronized documentation
```

### 3.2 Dışa Aktarılan Sözleşmeler, İşlevler ve Semboller (AST Gerçekliği)

Tam `30` kayıtlık AST sembol anlık görüntüsü `WORLD-OF-METARANG/code-graph/snapshots/repos/token-psc.symbols.json` içinde arşivlenmiştir:

| Sembol / Sözleşme / Yapı | Tür | Kaynak Dosya ve Satır |
| :--- | :--- | :--- |
| `PSCToken` | `contract` | `src/ParadiseSupplyChain.sol:14` |
| `PSCToken.TOTAL_SUPPLY` | `constant` | `src/ParadiseSupplyChain.sol:20` |
| `PSCToken.setTreasury` | `function` | `src/ParadiseSupplyChain.sol:39` |
| `PSCToken.treasurySet` | `function` | `src/ParadiseSupplyChain.sol:57` |
| `PSCTreasury` | `contract` | `src/PSCTreasury.sol:13` |
| `PSCTreasury.EXECUTOR_ROLE` | `constant` | `src/PSCTreasury.sol:26` |
| `PSCTreasury.TIMELOCK_ROLE` | `constant` | `src/PSCTreasury.sol:27` |
| `PSCTreasury.ANNUAL_RELEASE_BPS` | `constant` | `src/PSCTreasury.sol:31` |
| `PSCTreasury.INITIAL_RELEASE_DATE` | `constant` | `src/PSCTreasury.sol:39` |
| `PSCTreasury.initialize` | `function` | `src/PSCTreasury.sol:127` |
| `PSCTreasury.updateWallets` | `function` | `src/PSCTreasury.sol:180` |
| `PSCTreasury.releaseAnnual` | `function` | `src/PSCTreasury.sol:210` |
| `PSCTreasury.rescueTokens` | `function` | `src/PSCTreasury.sol:255` |
| `PSCTreasury.getRemainingSupply` | `function` | `src/PSCTreasury.sol:266` |
| `PSCTreasury.getTimeUntilNextRelease` | `function` | `src/PSCTreasury.sol:270` |
| `SupplyChainModule` | `contract` | `src/SupplyChainModule.sol:15` |
| `SupplyChainModule.OPERATOR_ROLE` | `constant` | `src/SupplyChainModule.sol:24` |
| `SupplyChainModule.BURN_BPS` | `constant` | `src/SupplyChainModule.sol:27` |
| `SupplyChainModule.processFee` | `function` | `src/SupplyChainModule.sol:62` |
| `SupplyChainModule.processFeeWithPermit` | `function` | `src/SupplyChainModule.sol:69` |
| `SupplyChainModule.rescueTokens` | `function` | `src/SupplyChainModule.sol:90` |
| `MerkleAirdrop` | `contract` | `src/MerkleAirdrop.sol:15` |
| `MerkleAirdrop.initializeAirdrop` | `function` | `src/MerkleAirdrop.sol:72` |
| `MerkleAirdrop.claimAirdrop` | `function` | `src/MerkleAirdrop.sol:93` |
| `MerkleAirdrop.releaseVested` | `function` | `src/MerkleAirdrop.sol:116` |
| `MerkleAirdrop.executeClawback` | `function` | `src/MerkleAirdrop.sol:134` |
| `MerkleAirdrop.rescueTokens` | `function` | `src/MerkleAirdrop.sol:156` |
| `MerkleAirdrop.getClaimableAmount` | `function` | `src/MerkleAirdrop.sol:193` |
| `PSCTest` | `test_contract` | `src/testPSC.t.sol:17` |
| `MetaRang Unified Governance & CI` | `workflow` | `.github/workflows/metarang-core.yml:5` |

---

## 4. Sözleşmeler, Tokenomik ve 3 Yönlü ABI Eşitlik Doğrulaması

### 4.1 Depolar Arası Sözleşme, Tokenomik ve ABI Eşitlik Matrisi

| Sözleşme / Eş Depo | Arayüz / Spesifikasyon | Denetim Doğrulama Durumu (`AUDIT-v2026.12.19-R3`) |
| :--- | :--- | :--- |
| `PSCToken` (`src/ParadiseSupplyChain.sol`) | ERC-20 + ERC-20Burnable + ERC-20Permit (`200,000,000 * 1e18` cap, `setTreasury`) | CHARTER CAP VERIFIED; `SEC-PSC-02` (`setTreasury` checks `balance == 0` instead of `== TOTAL_SUPPLY`) |
| `PSCTreasury` (`src/PSCTreasury.sol`) | Year-1 `20M` PSC (`2M/8M/2M/4M/4M`) + `10%` annual decay from `1825545600 + 365d` | DECAY MATH VERIFIED (`18M`, `16.2M`, `14.58M`, `13.122M`, `11.8098M`); `SEC-PSC-01` & `SEC-PSC-02` active |
| `SupplyChainModule` (`src/SupplyChainModule.sol`) | `OPERATOR_ROLE` fee collection (`10%` burn / `90%` Treasury) + EIP-2612 permit fallback | PARTIAL (`SEC-PSC-03`: compromised operator can drain any user allowance; invalid permit silently falls back) |
| `MerkleAirdrop` (`src/MerkleAirdrop.sol`) | Double-hashed OpenZeppelin leaf, `90d` claim, `60d` cliff, `365d` linear vest, `605d` clawback | PARTIAL (`SEC-PSC-01`: `_timelock == msg.sender` lockout; leaf lacks `block.chainid` & `address(this)`) |
| `blockchain-abi` (`PSCToken.abi.json`) | Published `PSCToken` ABI (`PSC_ABI.json.txt` -> `dist/abis/PSCToken.abi.json`) | BROKEN (`0/21` functions match: published ABI is legacy `StepVestingWallet`; Treasury/Module/Airdrop absent) |
| `defi-uniswap-liquidity` (`scripts/uniswap-config.js`) | Year-1 `PUBLIC_OFFERING_AMOUNT` (`4,000,000` PSC) -> `4,000,000 PSC : 3.0 ETH` pool | ALIGNED IN `scripts/uniswap-config.js`; DIVERGENT IN STALE ROOT `uniswap-config.js` (`1,000,000` PSC) |

### 4.2 Standart Entegrasyon, Doğrulama ve ABI Kullanım Parçacığı

```solidity
// Verified PSC Annual Decay Math (PSCTreasury.sol:218-233)
// Year 1 Launch (Nov 6, 2027 = 1825545600): 20,000,000 PSC distributed -> 180,000,000 PSC locked
// Year 2 (Nov 5, 2028): 10% of 180,000,000 = 18,000,000 PSC (Dev 1.8M | F1 3.6M | F2 3.6M | Cons 1.8M | Pub 7.2M)
// Year 3: 10% of 162,000,000 = 16,200,000 PSC -> 145,800,000 PSC remaining
// Year 4: 10% of 145,800,000 = 14,580,000 PSC -> 131,220,000 PSC remaining

// Required P0 Guard (MR-PSC-01-SECURITY-HARDEN) in PSCTreasury.initialize() & MerkleAirdrop.initializeAirdrop():
if (timelockAddress == address(0) || timelockAddress == msg.sender || timelockAddress.code.length == 0) {
    revert InvalidParameters();
}
```

---

## 5. Kesin Kurulum, Senkronizasyon, Derleme ve Yerel Doğrulama Komutları

```bash
# 1. Inspect Solidity sources and tokenomics constants (read-only verification)
python3 -c "import pathlib; fs=sorted(pathlib.Path('src').glob('*.sol')); print(len(fs), [f.name for f in fs])"
grep -n "TOTAL_SUPPLY\|ANNUAL_RELEASE_BPS\|INITIAL_RELEASE_DATE" src/ParadiseSupplyChain.sol src/PSCTreasury.sol

# 2. Check CRLF line endings on existing contracts (documented in SEC-PSC-04)
python3 -c "import pathlib; print([str(p) for p in sorted(pathlib.Path('src').glob('*.sol')) if b'\r\n' in p.read_bytes()])"

# 3. After MR-PSC-02-FOUNDRY-ARB-ABI initializes submodules & fixes test paths:
# git submodule update --init --recursive && forge build --sizes && forge test -vvv
```

---

## 6. Ortam, Ağ (`42161`) ve Güvenlik Yapılandırma Matrisi

| Yapılandırma Anahtarı / Parametre | Kapsam / Ağ Katmanı | Operasyonel Rol ve Güvenlik Sınırı |
| :--- | :--- | :--- |
| `MAINNET_RPC_URL` / `SEPOLIA_RPC_URL` | `.env.example:2-3` (Legacy Ethereum) | DRIFT (`SEC-PSC-04`): Must be migrated to `ARBITRUM_ONE_RPC_URL` (`chainId: 42161`) and `ARBITRUM_SEPOLIA_RPC_URL` (`421614`). |
| `PSC_MAINNET_ADDRESS` | `.env.example:6` | Placeholder (`0x...`); replace with verified Arbitrum One `PSCToken` deployment address after P0 audit. |
| `PRIVATE_KEY` | `.env.example:10` (Deployer) | Never commit live keys; production deployment must use hardware signer / Gnosis Safe + TimelockController. |
| `INITIAL_RELEASE_DATE` | `src/PSCTreasury.sol:39` (`1825545600`) | Hardcoded Nov 6, 2027 00:00:00 UTC; Year-2 release unlocks `+ 365 days` (`1857081600`, Nov 5, 2028 UTC). |
| `ANNUAL_RELEASE_BPS` | `src/PSCTreasury.sol:31` (`1000`) | Immutable `10.00%` of current Treasury balance; split `10%` Dev / `40%` Founders / `10%` Consultant / `40%` Public. |

---

## 7. Sıfır İstisna 4 Kapılı `ci-actions@v2` Yönetişimi ve Aktif Denetim Bulguları

### 7.1 Dört Zorunlu Sıfır İstisna CI/CD Sert Kapısı

| Sert Kapı | Yeniden Kullanılabilir İş Akışı (`ci-actions@v2`) | Deterministik Uygulama Kapsamı |
| :--- | :--- | :--- |
| Kapı 1: `governance` | `reusable-pr-governance.yml@v2` | Conventional Commit PR başlığını, `Signed-off-by` DCO imzasını, `Citizen-ID`, `Task-UID` ve `Closes WORLD-OF-METARANG/<repo>#<num>` bağlantısını doğrular. |
| Kapı 2: `auto-ci` + `domain-pr-gates` | `reusable-auto-ci.yml@v2` ve `reusable-domain-pr-gates.yml@v2` | Yığın algılama, Foundry/Solidity/Node/JSON doğrulamaları, ABI şema kontrolleri ve katı LF satır sonu denetimi yürütür. |
| Kapı 3: `security-gate` | `reusable-security-gate.yml@v2` | Zero-Override politikası altında Gitleaks sır taraması, Semgrep SAST, Trivy bağımlılık taraması, 40 karakterlik Action SHA sabitleme ve AI Red-Team denetimi çalıştırır. |
| Kapı 4: `ai-spec-gate` | `reusable-ai-spec-gate.yml@v2` | PR farkını bağlı `task-hub` zorunlu spesifikasyonuna ve iki dilli `docs/tasks/<TASK-UID>/README.md` teslim belgesine karşı satır satır denetler. |

### 7.2 Aktif Akıllı Sözleşme, `sharp-edges`, `insecure-defaults` ve CI İzleme Listesi (`AUDIT-v2026.12.19-R3`)

| Bulgu Kimliği | Önem | Dosya:Satır Çapası ve Commit Atfı | Doğrulanmış Adli Kanıt ve Etki |
| :--- | :---: | :--- | :--- |
| `SEC-PSC-01` | **HIGH** | `src/PSCTreasury.sol:171-175; src/MerkleAirdrop.sol:86-88` (`ef0af3af | 2026-11-17 | Parsa.Rad | Add files via upload (#10)`) | **Admin self-revocation lockout sharp-edge (`timelock == msg.sender`) and missing timelock contract check** — Both `PSCTreasury.initialize()` (lines 171-175) and `MerkleAirdrop.initializeAirdrop()` (lines 86-88) call `_grantRole(DEFAULT_ADMIN_ROLE, timelock)` and immediately call `_revokeRole(DEFAULT_ADMIN_ROLE, msg.sender)`. If `timelock == msg.sender`, `DEFAULT_ADMIN_ROLE` is permanently revoked from the only administrator (irrecoverable lockout). Neither function validates `timelock.code.length > 0`, allowing an EOA to control `updateWallets()`, `rescueTokens()`, and `executeClawback()` without a real TimelockController. |
| `SEC-PSC-02` | **HIGH** | `src/ParadiseSupplyChain.sol:32,39-52; src/PSCTreasury.sol:139,210-253` (`ef0af3af | 2026-11-17 | Parsa.Rad | Add files via upload (#10)`) | **Two-step custody race, exact-balance `initialize()` brick, pre-launch distribution bypass & dust release edge case** — `PSCToken` mints all `200,000,000 * 1e18` PSC to deployer EOA; `setTreasury()` checks only `balance == 0` instead of `balance == TOTAL_SUPPLY`, while `PSCTreasury.initialize()` enforces strict equality `balanceOf(address(this)) != TOTAL_SUPPLY_CAP`, so any 1-wei transfer/burn or premature fee transfer bricks initialization forever. `initialize()` also omits `block.timestamp >= INITIAL_RELEASE_DATE` (allowing early release of 20M PSC before Nov 6, 2027), and `releaseAnnual()` omits `if (annualAmount == 0) revert` when `currentBalance < 10`. |
| `SEC-PSC-03` | **HIGH** | `src/SupplyChainModule.sol:62-88; blockchain-abi/PSC_ABI.json.txt` (`ef0af3af | 2026-11-17 | Parsa.Rad (#10); e46f869d | 2026-06-16 | Parsa.Rad`) | **Unbounded `OPERATOR_ROLE` allowance drain surface & `0/21` ABI mismatch in `blockchain-abi`** — `SupplyChainModule.processFee()` and `processFeeWithPermit()` allow `OPERATOR_ROLE` to pull any pre-approved PSC balance from `payer` (burning 10%, sending 90% to Treasury), and the `catch` fallback silently proceeds on invalid/expired permit signatures whenever allowance suffices — creating catastrophic blast radius if users grant unlimited approvals and an operator key leaks. Additionally, `blockchain-abi/dist/abis/PSCToken.abi.json` is actually a `StepVestingWallet` ABI (`0/21` overlap with `PSCToken`), and `PSCTreasury`/`SupplyChainModule`/`MerkleAirdrop` have zero ABIs. |
| `SEC-PSC-04` | **MEDIUM** | `src/testPSC.t.sol:5-8; .env.example:2-7; package.json.json:1-5; .github/workflows/metarang-core.yml:34` (`667277d5 | 2026-11-18 | Parsa.Rad (#13); 41217b67 | 2026-11-18 | theAwmin (#24); ef1a4ae1 | 2026-09-30 | Parsa.Rad; 60164d31 | 2026-12-17 | hosseinqadiri`) | **Uncompilable Foundry test paths, broken `package.json.json`, missing Arbitrum One `42161` config, CRLF line endings & CI queue drift** — `src/testPSC.t.sol` sits in `src/` with nonexistent `../src/contracts/*.sol` imports and empty submodules (`lib/forge-std`, `lib/openzeppelin-contracts`); `.env.example` configures Ethereum Mainnet/Sepolia instead of Arbitrum One (`42161`); `package.json.json` has a double extension pointing to deleted scripts; all 4 `.sol` files have `CRLF` (`\r\n`) and `SPDX-License-Identifier: MIT` vs root `AGPL-3.0`; and `.github/workflows/metarang-core.yml:34` sets `ai-spec-gate.needs: [governance]` instead of `[governance, security-gate]`. |

---

## 8. `task-hub` Issue-First İş Akışı, XP Atfı ve 5 Yönetişim Kasası

40 depoluk **MetaRang Evreni (WORLD-OF-METARANG)** ekosistemindeki tüm akıllı sözleşme, DeFi betiği, ABI ve dokümantasyon değişiklikleri `WORLD-OF-METARANG/task-hub` tarafından yönetilen tek giriş noktalı yaşam döngüsünü izler. `main` dalına doğrudan push yasaktır. Katkıda bulunanlar onaylı bir `Task-UID` alır, dalı göndermeden önce yerel Sub-Issues API ile alt issue'yu bağlar, her commit'i DCO (`git commit -s`) ile imzalar ve 4 bölümlü iki dilli PR şablonu ile sunar.

**Senkronize 5 Yönetişim Kasası Arşivi (`AUDIT-v2026.12.19-R3` · `37/40` Kapsam):**
- **Vault 1 (`audit-engine`):** `catalog/blockchain-cryptography/token-psc/FORENSIC_DOSSIER.md` & `technical-analysis.json` (`v2.3.0`)
- **Vault 2 (`code-graph`):** `snapshots/repos/token-psc.symbols.json` (`30` entries)
- **Vault 3 (`repo-topology`):** `topology/agents-guides/token-psc.GEMINI.md` (mirrored to root `GEMINI.md`)
- **Vault 4 (`executive-specs`):** `architecture/dossiers/blockchain-cryptography/token-psc-charter.md`
- **Vault 5 (`metarang-media`):** `geo-dossiers/token-psc.md` (`Schema.org/SoftwareSourceCode`)

</div>

---

<!-- METARANG-GOV-GRAPH:START -->
## Canlı Yönetişim, Çapraz Depo Topolojisi ve Master Sheet Grafiği

![GOV-STAGE-11](https://img.shields.io/badge/Governance-PR_%E2%86%92_main_(ci--actions%40v2)-10b981)

- **Resmî Rol ve Mimari Katman:** `token-psc` · `blockchain` / `blockchain-cryptography` (`ci_profile: solidity-foundry`) — Arbitrum Solidity ERC-20 PSCToken (200M cap, 10% decay) & vesting contracts | قرارداد هوشمند توکن PSC روی آربیتروم با سقف ۲۰۰ میلیون و میرایی ۱۰٪
- **GOV-STAGE-11 Teslimat Hattı:** Standart yönetişim kapılı `PR -> main` (`dokploy_stage_enabled: false`)
- **Yönetişim Kontrol Düzlemi Depoları:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [Yaşayan Anayasa `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **Üst Akış Sağlayıcılar:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **Alt Akış Tüketiciler (`LOCKSTEP` Eşleri):** [`contracts-citizen-levels`](https://github.com/WORLD-OF-METARANG/contracts-citizen-levels)
- **Kataloglanmış Çekirdek Algoritmalar (`GOV-ALGO-10`):** [`ALG-TOK-01`](https://github.com/WORLD-OF-METARANG/token-psc/blob/main/src/PSCTreasury.sol#L210-L253) (releaseAnnual) · [`ALG-TOK-02`](https://github.com/WORLD-OF-METARANG/token-psc/blob/main/src/MerkleAirdrop.sol#L93-L114) (claimAirdrop) · [Merkezî Kayıt Defteri](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **Canlı 10 Sekmeli Master Google Sheet (Herkese Açık Yorumcu Bağlantıları):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
