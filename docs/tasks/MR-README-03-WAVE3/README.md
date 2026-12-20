# MR-README-03-WAVE3 — Full-Depth 8-Section, 7-Language Documentation & Web3 Forensic Sync (`WORLD-OF-METARANG/token-psc`)

## English Architecture & Handoff Summary

- **Task-UID:** `MR-README-03-WAVE3`
- **Citizen-ID:** `HM-2000001` (`@hosseinqadiri`)
- **Parent Hub Issue:** `WORLD-OF-METARANG/task-hub#106`
- **Linked Sub-Issue:** `WORLD-OF-METARANG/token-psc#28`
- **Audit Baseline:** `AUDIT-v2026.12.19-R3` · **Stage:** `stage8a-web3` (`37/40`) · **Baseline SHA:** `60164d31087a9c49d3248d5874251ced2559107b`

### Verified Deliverables (Zero Production Contract / CI Mutations)
1. **Canonical 7-Language `README.md` Bundle:** Authored complete un-summarized 8-section documentation in `README.md` (`en-US`) and `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md` (`dir="rtl"` for `fa-IR` & `ar-SA`) with `Schema.org/SoftwareSourceCode` microdata, 3 live `audit-engine` SVG badges, Mermaid architecture/sequence diagrams, AST symbol tables, and 3-way Arbitrum One (`42161`) ABI/tokenomics parity matrices.
2. **Canonical `GEMINI.md` Agent Guide:** Synchronized verbatim with `WORLD-OF-METARANG/repo-topology/topology/agents-guides/token-psc.GEMINI.md`.
3. **Commit-Attributed Smart-Contract & DeFi Forensics (`sharp-edges` + `insecure-defaults`):**
- `SEC-PSC-01` (**HIGH**): Admin self-revocation lockout sharp-edge (`timelock == msg.sender`) and missing timelock contract check (`src/PSCTreasury.sol:171-175; src/MerkleAirdrop.sol:86-88`)
- `SEC-PSC-02` (**HIGH**): Two-step custody race, exact-balance `initialize()` brick, pre-launch distribution bypass & dust release edge case (`src/ParadiseSupplyChain.sol:32,39-52; src/PSCTreasury.sol:139,210-253`)
- `SEC-PSC-03` (**HIGH**): Unbounded `OPERATOR_ROLE` allowance drain surface & `0/21` ABI mismatch in `blockchain-abi` (`src/SupplyChainModule.sol:62-88; blockchain-abi/PSC_ABI.json.txt`)
- `SEC-PSC-04` (**MEDIUM**): Uncompilable Foundry test paths, broken `package.json.json`, missing Arbitrum One `42161` config, CRLF line endings & CI queue drift (`src/testPSC.t.sol:5-8; .env.example:2-7; package.json.json:1-5; .github/workflows/metarang-core.yml:34`)
4. **Synchronized 5-Vault Archive (`37/40`):** Cross-linked to `audit-engine#10`, `code-graph#8`, `repo-topology#7`, `executive-specs#6`, and `metarang-media#109`.

### Local Verification Commands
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

<div dir="rtl" lang="fa-IR">

## خلاصه معماری و تحویل تسک (فارسی)

- **شناسه تسک (`Task-UID`):** `MR-README-03-WAVE3`
- **شناسه شهروندی (`Citizen-ID`):** `HM-2000001` (`@hosseinqadiri`)
- **ایشوی والد:** `WORLD-OF-METARANG/task-hub#106`
- **زیر‌ایشوی مخزن:** `WORLD-OF-METARANG/token-psc#28`
- **کامیت پایه:** `60164d31087a9c49d3248d5874251ced2559107b` (`AUDIT-v2026.12.19-R3` · مرحله `stage8a-web3`)

### اقلام تحویلی راستی‌آزمایی‌شده (بدون تغییر در کد قراردادهای تولیدی)
1. بازنویسی کامل و بدون خلاصه‌سازی ۸ بخش استاندارد در `README.md` و ۶ فایل `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md` با هدر `Schema.org/SoftwareSourceCode`، جهت `dir="rtl"` برای فارسی و عربی و ۳ نشان زنده SVG.
2. همگام‌سازی کامل `GEMINI.md` با خزانه `repo-topology` و ثبت دقیق یافته‌های ممیزی قراردادهای هوشمند، توکنومیکس و تطبیق سه‌جانبه ABI شبکه Arbitrum One (`42161`).
3. حفظ کامل سلامت کدهای تولیدی و پایش `0 CRLF` روی تمامی فایل‌های مستندات جدید.

</div>
