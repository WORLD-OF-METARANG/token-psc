<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 0ec59401b033 -->
<div dir="rtl" lang="fa-IR" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / token-psc" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/token-psc" />
  <meta itemprop="programmingLanguage" content="Solidity ^0.8.20 (OpenZeppelin v5 ERC20, ERC20Burnable, ERC20Permit, AccessControl, ReentrancyGuard, SafeERC20, MerkleProof), Foundry" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="fa-IR" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**زبان‌های رسمی (۷/۷):** [English](https://github.com/WORLD-OF-METARANG/token-psc/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/token-psc/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/token-psc/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/token-psc/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/token-psc/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/token-psc/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/token-psc/blob/main/docs/i18n/README.ja.md)
> **Governance Role (`blockchain-cryptography` · `REPO-031`):** مجموعه قراردادهای هوشمند توکن اقتصادی پایه **متاورس رنگ (متارنگ)** (`REPO-031`، `Paradise Supply Chain` / `PSC`) روی شبکه Arbitrum One (`chainId: 42161`). این مخزن شامل سقف قطعی `200,000,000 * 1e18` در `PSCToken` (`ERC20`، `ERC20Burnable`، `ERC20Permit`)، توزیع سال اول `20,000,000` PSC (`2M` تیم، `8M` بنیان‌گذاران، `2M` مشاور، `4M` ایردراپ مرکل و `4M` عرضه نقدینگی Uniswap V3) و انتشار سالانه `10%` با زوال نمایی از موجودی باقی‌مانده خزانه (`180M -> 162M -> 145.8M`) از نوامبر ۲۰۲۸ در `PSCTreasury`، ماژول `SupplyChainModule` با `10%` توکن‌سوزی و `90%` بازگشت به خزانه و قرارداد `MerkleAirdrop` با پنجره `90` روزه، قفل `60` روزه و وستینگ خطی `365` روزه است. ممیزی `sharp-edges`/`insecure-defaults` تعداد ۳ یافته `HIGH` (قفل دائمی ادمین هنگام `timelock == msg.sender`، قفل شدن `initialize()` بر اثر تساوی دقیق موجودی و نبود گارد تاریخ راه‌اندازی، ریسک تخلیه `allowance` توسط `OPERATOR_ROLE` و انطباق `0/21` با `blockchain-abi`) و ۱ یافته `MEDIUM` (مسیرهای خراب تست Foundry، نبود پیکربندی Arbitrum `42161` و فایل `package.json.json`) را ثبت کرد.
<!-- METARANG-7LANG-HEADER-END -->

# `WORLD-OF-METARANG / token-psc` (قرارداد هوشمند توکن PSC، خزانه زوال نمایی ۱۰٪، ماژول کارمزد و ایردراپ مرکل)

مجموعه قراردادهای هوشمند توکن اقتصادی پایه **متاورس رنگ (متارنگ)** (`REPO-031`، `Paradise Supply Chain` / `PSC`) روی شبکه Arbitrum One (`chainId: 42161`). این مخزن شامل سقف قطعی `200,000,000 * 1e18` در `PSCToken` (`ERC20`، `ERC20Burnable`، `ERC20Permit`)، توزیع سال اول `20,000,000` PSC (`2M` تیم، `8M` بنیان‌گذاران، `2M` مشاور، `4M` ایردراپ مرکل و `4M` عرضه نقدینگی Uniswap V3) و انتشار سالانه `10%` با زوال نمایی از موجودی باقی‌مانده خزانه (`180M -> 162M -> 145.8M`) از نوامبر ۲۰۲۸ در `PSCTreasury`، ماژول `SupplyChainModule` با `10%` توکن‌سوزی و `90%` بازگشت به خزانه و قرارداد `MerkleAirdrop` با پنجره `90` روزه، قفل `60` روزه و وستینگ خطی `365` روزه است. ممیزی `sharp-edges`/`insecure-defaults` تعداد ۳ یافته `HIGH` (قفل دائمی ادمین هنگام `timelock == msg.sender`، قفل شدن `initialize()` بر اثر تساوی دقیق موجودی و نبود گارد تاریخ راه‌اندازی، ریسک تخلیه `allowance` توسط `OPERATOR_ROLE` و انطباق `0/21` با `blockchain-abi`) و ۱ یافته `MEDIUM` (مسیرهای خراب تست Foundry، نبود پیکربندی Arbitrum `42161` و فایل `package.json.json`) را ثبت کرد.

> **اعلان امنیتی و مخزن عمومی:** هرگز کلیدهای خصوصی (Private Key)، عبارت‌های بازیابی، کلیدهای RPC عملیاتی، فایل‌های `.env` محرمانه یا اعتبارنامه‌های رمزنگاری‌نشده را در شاخه‌ها، ایشوها یا Pull Requestهای عمومی ثبت نکنید. آسیب‌پذیری‌های قرارداد هوشمند و DeFi را صرفاً به‌صورت محرمانه مطابق `SECURITY.md` گزارش دهید.

---

## ۱. نقش معماری و طبقه‌بندی حاکمیتی چهاربعدی (4D Taxonomy)

مجموعه قراردادهای هوشمند توکن اقتصادی پایه **متاورس رنگ (متارنگ)** (`REPO-031`، `Paradise Supply Chain` / `PSC`) روی شبکه Arbitrum One (`chainId: 42161`). این مخزن شامل سقف قطعی `200,000,000 * 1e18` در `PSCToken` (`ERC20`، `ERC20Burnable`، `ERC20Permit`)، توزیع سال اول `20,000,000` PSC (`2M` تیم، `8M` بنیان‌گذاران، `2M` مشاور، `4M` ایردراپ مرکل و `4M` عرضه نقدینگی Uniswap V3) و انتشار سالانه `10%` با زوال نمایی از موجودی باقی‌مانده خزانه (`180M -> 162M -> 145.8M`) از نوامبر ۲۰۲۸ در `PSCTreasury`، ماژول `SupplyChainModule` با `10%` توکن‌سوزی و `90%` بازگشت به خزانه و قرارداد `MerkleAirdrop` با پنجره `90` روزه، قفل `60` روزه و وستینگ خطی `365` روزه است. ممیزی `sharp-edges`/`insecure-defaults` تعداد ۳ یافته `HIGH` (قفل دائمی ادمین هنگام `timelock == msg.sender`، قفل شدن `initialize()` بر اثر تساوی دقیق موجودی و نبود گارد تاریخ راه‌اندازی، ریسک تخلیه `allowance` توسط `OPERATOR_ROLE` و انطباق `0/21` با `blockchain-abi`) و ۱ یافته `MEDIUM` (مسیرهای خراب تست Foundry، نبود پیکربندی Arbitrum `42161` و فایل `package.json.json`) را ثبت کرد.

| بُعد حاکمیتی | مقدار راستی‌آزمایی‌شده از کد منبع | مرجع رسمی |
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

## ۲. معماری میان‌مخزنی و توپولوژی شبکه Arbitrum One (`42161`)

### ۲.۱ نمودار جریان وابستگی‌ها و شعاع اثر میان‌مخزنی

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

### ۲.۲ نمودار توالی اجرا روی زنجیره، حضانت و راستی‌آزمایی ABI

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

## ۳. کالبدشکافی کد منبع و ماتریس کامل نمادهای استخراج‌شده

### ۳.۱ ساختار راستی‌آزمایی‌شده دایرکتوری‌های مخزن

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

### ۳.۲ فهرست کامل قراردادها، توابع و نمادهای اکسپورت‌شده (مبتنی بر AST)

تصویر کامل `30` نماد AST در `WORLD-OF-METARANG/code-graph/snapshots/repos/token-psc.symbols.json` بایگانی شده است:

| نماد / قرارداد / فایل | نوع | مسیر فایل و شماره خط |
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

## ۴. راستی‌آزمایی قراردادها، توکنومیکس و انطباق سه‌جانبه ABI

### ۴.۱ ماتریس انطباق میان‌مخزنی قرارداد، توکنومیکس و ABI

| قرارداد / سطح همسایه | رابط / مشخصات فنی | وضعیت ممیزی (`AUDIT-v2026.12.19-R3`) |
| :--- | :--- | :--- |
| `PSCToken` (`src/ParadiseSupplyChain.sol`) | ERC-20 + ERC-20Burnable + ERC-20Permit (`200,000,000 * 1e18` cap, `setTreasury`) | CHARTER CAP VERIFIED; `SEC-PSC-02` (`setTreasury` checks `balance == 0` instead of `== TOTAL_SUPPLY`) |
| `PSCTreasury` (`src/PSCTreasury.sol`) | Year-1 `20M` PSC (`2M/8M/2M/4M/4M`) + `10%` annual decay from `1825545600 + 365d` | DECAY MATH VERIFIED (`18M`, `16.2M`, `14.58M`, `13.122M`, `11.8098M`); `SEC-PSC-01` & `SEC-PSC-02` active |
| `SupplyChainModule` (`src/SupplyChainModule.sol`) | `OPERATOR_ROLE` fee collection (`10%` burn / `90%` Treasury) + EIP-2612 permit fallback | PARTIAL (`SEC-PSC-03`: compromised operator can drain any user allowance; invalid permit silently falls back) |
| `MerkleAirdrop` (`src/MerkleAirdrop.sol`) | Double-hashed OpenZeppelin leaf, `90d` claim, `60d` cliff, `365d` linear vest, `605d` clawback | PARTIAL (`SEC-PSC-01`: `_timelock == msg.sender` lockout; leaf lacks `block.chainid` & `address(this)`) |
| `blockchain-abi` (`PSCToken.abi.json`) | Published `PSCToken` ABI (`PSC_ABI.json.txt` -> `dist/abis/PSCToken.abi.json`) | BROKEN (`0/21` functions match: published ABI is legacy `StepVestingWallet`; Treasury/Module/Airdrop absent) |
| `defi-uniswap-liquidity` (`scripts/uniswap-config.js`) | Year-1 `PUBLIC_OFFERING_AMOUNT` (`4,000,000` PSC) -> `4,000,000 PSC : 3.0 ETH` pool | ALIGNED IN `scripts/uniswap-config.js`; DIVERGENT IN STALE ROOT `uniswap-config.js` (`1,000,000` PSC) |

### ۴.۲ قطعه کد رسمی یکپارچه‌سازی، راستی‌آزمایی و استفاده از ABI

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

## ۵. دستورات دقیق نصب، همگام‌سازی، بیلد و اعتبارسنجی محلی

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

## ۶. ماتریس پیکربندی محیط، شبکه (`42161`) و مرزهای امنیتی

| کلید پیکربندی / پارامتر | حوزه / لایه شبکه | نقش عملیاتی و مرز امنیتی |
| :--- | :--- | :--- |
| `MAINNET_RPC_URL` / `SEPOLIA_RPC_URL` | `.env.example:2-3` (Legacy Ethereum) | DRIFT (`SEC-PSC-04`): Must be migrated to `ARBITRUM_ONE_RPC_URL` (`chainId: 42161`) and `ARBITRUM_SEPOLIA_RPC_URL` (`421614`). |
| `PSC_MAINNET_ADDRESS` | `.env.example:6` | Placeholder (`0x...`); replace with verified Arbitrum One `PSCToken` deployment address after P0 audit. |
| `PRIVATE_KEY` | `.env.example:10` (Deployer) | Never commit live keys; production deployment must use hardware signer / Gnosis Safe + TimelockController. |
| `INITIAL_RELEASE_DATE` | `src/PSCTreasury.sol:39` (`1825545600`) | Hardcoded Nov 6, 2027 00:00:00 UTC; Year-2 release unlocks `+ 365 days` (`1857081600`, Nov 5, 2028 UTC). |
| `ANNUAL_RELEASE_BPS` | `src/PSCTreasury.sol:31` (`1000`) | Immutable `10.00%` of current Treasury balance; split `10%` Dev / `40%` Founders / `10%` Consultant / `40%` Public. |

---

## ۷. حاکمیت ۴ دروازه سخت‌گیرانه `ci-actions@v2` و یافته‌های فعال ممیزی

### ۷.۱ چهار دروازه اجباری بدون استثنا (Zero-Override CI/CD)

| دروازه سخت‌گیرانه | ورک‌فلو قابل استفاده مجدد (`ci-actions@v2`) | دامنه اعمال قطعی |
| :--- | :--- | :--- |
| دروازه ۱: `governance` | `reusable-pr-governance.yml@v2` | راستی‌آزمایی عنوان استاندارد Conventional Commit، امضای DCO (`Signed-off-by`)، شناسه شهروندی (`Citizen-ID`)، `Task-UID` و اتصال `Closes WORLD-OF-METARANG/<repo>#<num>`. |
| دروازه ۲: `auto-ci` + `domain-pr-gates` | `reusable-auto-ci.yml@v2` و `reusable-domain-pr-gates.yml@v2` | تشخیص خودکار استک، اجرای تست‌های Foundry/Solidity/Node/JSON، بررسی اسکیمای ABI و الزام پایان خط LF. |
| دروازه ۳: `security-gate` | `reusable-security-gate.yml@v2` | اسکن سکرت Gitleaks، تحلیل ایستا Semgrep SAST، اسکن وابستگی Trivy، پین‌کردن ۴۰ کاراکتری Commit SHA اکشن‌ها و ممیزی تیم قرمز هوش مصنوعی تحت سیاست Zero-Override. |
| دروازه ۴: `ai-spec-gate` | `reusable-ai-spec-gate.yml@v2` | ممیزی خط‌به‌خط دیف PR در برابر مشخصات اجباری تسک در `task-hub` و سند دوزبانه تحویل در `docs/tasks/<TASK-UID>/README.md`. |

### ۷.۲ فهرست یافته‌های فعال قرارداد هوشمند، `sharp-edges`، `insecure-defaults` و CI (`AUDIT-v2026.12.19-R3`)

| شناسه یافته | شدت | مسیر فایل:خط و انتساب کامیت | شواهد کالبدشکافی و اثر امنیتی |
| :--- | :---: | :--- | :--- |
| `SEC-PSC-01` | **HIGH** | `src/PSCTreasury.sol:171-175; src/MerkleAirdrop.sol:86-88` (`ef0af3af | 2026-11-17 | Parsa.Rad | Add files via upload (#10)`) | **Admin self-revocation lockout sharp-edge (`timelock == msg.sender`) and missing timelock contract check** — Both `PSCTreasury.initialize()` (lines 171-175) and `MerkleAirdrop.initializeAirdrop()` (lines 86-88) call `_grantRole(DEFAULT_ADMIN_ROLE, timelock)` and immediately call `_revokeRole(DEFAULT_ADMIN_ROLE, msg.sender)`. If `timelock == msg.sender`, `DEFAULT_ADMIN_ROLE` is permanently revoked from the only administrator (irrecoverable lockout). Neither function validates `timelock.code.length > 0`, allowing an EOA to control `updateWallets()`, `rescueTokens()`, and `executeClawback()` without a real TimelockController. |
| `SEC-PSC-02` | **HIGH** | `src/ParadiseSupplyChain.sol:32,39-52; src/PSCTreasury.sol:139,210-253` (`ef0af3af | 2026-11-17 | Parsa.Rad | Add files via upload (#10)`) | **Two-step custody race, exact-balance `initialize()` brick, pre-launch distribution bypass & dust release edge case** — `PSCToken` mints all `200,000,000 * 1e18` PSC to deployer EOA; `setTreasury()` checks only `balance == 0` instead of `balance == TOTAL_SUPPLY`, while `PSCTreasury.initialize()` enforces strict equality `balanceOf(address(this)) != TOTAL_SUPPLY_CAP`, so any 1-wei transfer/burn or premature fee transfer bricks initialization forever. `initialize()` also omits `block.timestamp >= INITIAL_RELEASE_DATE` (allowing early release of 20M PSC before Nov 6, 2027), and `releaseAnnual()` omits `if (annualAmount == 0) revert` when `currentBalance < 10`. |
| `SEC-PSC-03` | **HIGH** | `src/SupplyChainModule.sol:62-88; blockchain-abi/PSC_ABI.json.txt` (`ef0af3af | 2026-11-17 | Parsa.Rad (#10); e46f869d | 2026-06-16 | Parsa.Rad`) | **Unbounded `OPERATOR_ROLE` allowance drain surface & `0/21` ABI mismatch in `blockchain-abi`** — `SupplyChainModule.processFee()` and `processFeeWithPermit()` allow `OPERATOR_ROLE` to pull any pre-approved PSC balance from `payer` (burning 10%, sending 90% to Treasury), and the `catch` fallback silently proceeds on invalid/expired permit signatures whenever allowance suffices — creating catastrophic blast radius if users grant unlimited approvals and an operator key leaks. Additionally, `blockchain-abi/dist/abis/PSCToken.abi.json` is actually a `StepVestingWallet` ABI (`0/21` overlap with `PSCToken`), and `PSCTreasury`/`SupplyChainModule`/`MerkleAirdrop` have zero ABIs. |
| `SEC-PSC-04` | **MEDIUM** | `src/testPSC.t.sol:5-8; .env.example:2-7; package.json.json:1-5; .github/workflows/metarang-core.yml:34` (`667277d5 | 2026-11-18 | Parsa.Rad (#13); 41217b67 | 2026-11-18 | theAwmin (#24); ef1a4ae1 | 2026-09-30 | Parsa.Rad; 60164d31 | 2026-12-17 | hosseinqadiri`) | **Uncompilable Foundry test paths, broken `package.json.json`, missing Arbitrum One `42161` config, CRLF line endings & CI queue drift** — `src/testPSC.t.sol` sits in `src/` with nonexistent `../src/contracts/*.sol` imports and empty submodules (`lib/forge-std`, `lib/openzeppelin-contracts`); `.env.example` configures Ethereum Mainnet/Sepolia instead of Arbitrum One (`42161`); `package.json.json` has a double extension pointing to deleted scripts; all 4 `.sol` files have `CRLF` (`\r\n`) and `SPDX-License-Identifier: MIT` vs root `AGPL-3.0`; and `.github/workflows/metarang-core.yml:34` sets `ai-spec-gate.needs: [governance]` instead of `[governance, security-gate]`. |

---

## ۸. جریان کاری Issue-First در `task-hub`، ثبت امتیاز XP و ۵ خزانه حاکمیتی

هرگونه تغییر در قراردادهای هوشمند، اسکریپت‌های DeFi، فایل‌های ABI یا مستندات در اکوسیستم ۴۰ مخزنی **متاورس رنگ (متارنگ)** تابع چرخه حاکمیتی تک‌نقطه ورود `WORLD-OF-METARANG/task-hub` است. پوش مستقیم روی شاخه `main` مطلقاً ممنوع است. مشارکت‌کنندگان ابتدا شناسه تاییدشده `Task-UID` را از `task-hub` دریافت کرده، زیر‌ایشوی مخزن مقصد را پیش از پوش از طریق Sub-Issues API متصل می‌کنند، تمامی کامیت‌ها را با DCO (`git commit -s`) امضا کرده، خروجی را در `docs/tasks/<TASK-UID>/README.md` مستند می‌کنند و PR را با قالب دوزبانه ۴ بخشی ثبت می‌نمایند. پس از ادغام، `task-hub` امتیاز XP مهندسی را محاسبه، رزومه بین‌المللی متن‌باز مشارکت‌کننده را به‌روزرسانی و رسید ۱۱ فیلدی امضاشده را به گروه بله مخزن ارسال می‌کند.

**آرشیو همگام ۵ خزانه حاکمیتی (`AUDIT-v2026.12.19-R3` · پوشش `۳۷/۴۰`):**
- **Vault 1 (`audit-engine`):** `catalog/blockchain-cryptography/token-psc/FORENSIC_DOSSIER.md` & `technical-analysis.json` (`v2.3.0`)
- **Vault 2 (`code-graph`):** `snapshots/repos/token-psc.symbols.json` (`30` entries)
- **Vault 3 (`repo-topology`):** `topology/agents-guides/token-psc.GEMINI.md` (mirrored to root `GEMINI.md`)
- **Vault 4 (`executive-specs`):** `architecture/dossiers/blockchain-cryptography/token-psc-charter.md`
- **Vault 5 (`metarang-media`):** `geo-dossiers/token-psc.md` (`Schema.org/SoftwareSourceCode`)

---

<!-- METARANG-GOV-GRAPH:START -->
## گراف زندهٔ حاکمیت، توپولوژی میان‌مخزنی و گوگل‌شیت مرکزی

![GOV-STAGE-11](https://img.shields.io/badge/Governance-PR_%E2%86%92_main_(ci--actions%40v2)-10b981)

- **نقش رسمی و لایهٔ معماری:** `token-psc` · `blockchain` / `blockchain-cryptography` (`ci_profile: solidity-foundry`) — Arbitrum Solidity ERC-20 PSCToken (200M cap, 10% decay) & vesting contracts | قرارداد هوشمند توکن PSC روی آربیتروم با سقف ۲۰۰ میلیون و میرایی ۱۰٪
- **مسیر تحویل GOV-STAGE-11:** مسیر استاندارد `PR -> main` با گیت‌های حاکمیتی (`dokploy_stage_enabled: false`)
- **مخزن‌های صفحهٔ کنترل حاکمیت:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [قانون اساسی زنده `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **تأمین‌کنندگان بالادستی:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **مصرف‌کنندگان پایین‌دستی (همتایان `LOCKSTEP`):** [`contracts-citizen-levels`](https://github.com/WORLD-OF-METARANG/contracts-citizen-levels)
- **الگوریتم‌های ثبت‌شدهٔ هسته (`GOV-ALGO-10`):** [`ALG-TOK-01`](https://github.com/WORLD-OF-METARANG/token-psc/blob/main/src/PSCTreasury.sol#L210-L253) (releaseAnnual) · [`ALG-TOK-02`](https://github.com/WORLD-OF-METARANG/token-psc/blob/main/src/MerkleAirdrop.sol#L93-L114) (claimAirdrop) · [رجیستری مرکزی](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **گوگل‌شیت مرکزی ۱۰ تبه (لینک‌های مستقیم عمومی با سطح Commenter):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->

</div>
