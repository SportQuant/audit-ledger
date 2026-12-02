# SportQuant Cryptographic Audit Ledger

[![Ledger Status: Active](https://img.shields.io/badge/Ledger-Active-00E599?style=flat-square)](https://sportquant.ai)
[![Protocol: Salted SHA-256 Commit-Reveal](https://img.shields.io/badge/Protocol-Salted_SHA--256_Commit--Reveal-0070F3?style=flat-square)](https://sportquant.ai)
[![Integrity: SHA-256 Immutable](https://img.shields.io/badge/Integrity-SHA--256-7928CA?style=flat-square)](https://sportquant.ai)

This repository serves as the official, public audit ledger for **[SportQuant](https://sportquant.ai)**. It provides cryptographic, mathematically irrefutable proof that our quantitative predictions and probability distributions are generated and locked prior to kickoff—guaranteeing **zero hindsight bias**, **zero retroactive tampering**, and **zero pre-match market leakage**.

---

## 🏛️ The Salted SHA-256 Commit-Reveal Protocol

To protect live trading alpha for active institutional subscribers while offering total transparency to historical auditors, SportQuant operates a strict two-stage **Salted SHA-256 Commit-Reveal Protocol**:

```
┌─────────────────────────────────────────────────────────────┐
│                PHASE 1: T-48h BLIND COMMIT                  │
│                                                             │
│  Proprietary        Deterministic        Public Git Commit  │
│  Model Output  ───► SHA-256 Hash    ───► (Probabilities     │
│  + 32-byte Salt     Computation          REDACTED)          │
└──────────────────────────────┬──────────────────────────────┘
                               │ Kickoff & Match Settlement
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                 PHASE 2: POST-MATCH REVEAL                  │
│                                                             │
│  Full Payload       Pure-Math Brier      Same File Overwrite│
│  + Salt Revealed──► Performance     ───► (Mathematically    │
│                     Scoring              Verifiable)        │
└─────────────────────────────────────────────────────────────┘
```

1. **Phase 1: T-48h Blind Commitment (`COMMITTED`)**
   - At the `T-48h` pre-kickoff lock window (strictly prior to `kickoff_utc`), our predictive engine formats a canonical JSON payload, injects a 32-byte cryptographic salt, and computes a SHA-256 hash.
   - **Only the SHA-256 hash and commit timestamp are committed to this repository.** The predicted probabilities, derivative markets, and salt remain secret to prevent market leakage.

2. **Phase 2: Post-Match Settlement & Reveal (`REVEALED`)**
   - After the match concludes and scores are finalized, the settlement pipeline rewrites the same file in place.
   - The file is updated to `REVEALED` status, revealing the `salt`, full `canonical_payload` (`model_provenance`, 14-contract binary surface across `1x2`, `btts`, `ou_0_5..ou_5_5`, and club goal spreads `-1.5`/`-2.5`, plus `model_diagnostics`), and pure math grading metrics (`actual_result`, `brier_score`, `home_score`, `away_score`, `n_contracts_scored`, `mean_binary_brier`, `mean_binary_log_loss`, and per-contract `contracts`).

---

## 📁 Repository Directory Structure

Ledger records follow a deterministic, matchweek-partitioned structure by sport/league, season year, and matchweek:

```plaintext
audit-ledger/
├── epl/
│   └── 2026/
│       ├── mw05/
│       │   ├── 2026-09-18-brentford-vs-chelsea.json
│       │   └── ...
│       ├── mw12/
│       │   ├── 2026-11-26-arsenal-vs-chelsea.json
│       │   └── ...
│       └── ...
├── CHANGELOG.md
├── LEDGER_README.md
└── verify_ledger.py
```

---

## 📄 Ledger Record Schemas (`schema_version: "2.1"` — Veritas v2.0 14-Contract Surface)

### Phase 1: Pre-Kickoff Blind Commitment (`COMMITTED`)

Pushed to GitHub at the **T-48h** pre-kickoff lock window (strictly prior to `kickoff_utc`). Contains strictly zero model probabilities or market data:

```json
{
  "status": "COMMITTED",
  "commit_utc": "2026-12-03T12:30:00Z",
  "sha256_hash": "4ae5cf3c69c0b6c46f0f267a791fdeda9a8da1f54418630b08cd71f21f9faff9"
}
```

### Phase 2: Post-Match Settlement & Reveal (`REVEALED`)

Rewritten to the exact same file path post-match (self-verifying `Chelsea 3–1 Liverpool` test vector):

```json
{
  "status": "REVEALED",
  "commit_utc": "2026-12-03T12:30:00Z",
  "revealed_utc": "2026-12-05T14:35:14Z",
  "sha256_hash": "4ae5cf3c69c0b6c46f0f267a791fdeda9a8da1f54418630b08cd71f21f9faff9",
  "canonical_payload": {
    "schema_version": "2.1",
    "sport": "soccer",
    "league": "epl",
    "match_id": "epl_2026_chelsea_liverpool",
    "home_team": "Chelsea",
    "away_team": "Liverpool",
    "kickoff_utc": "2026-12-05T12:30:00Z",
    "commit_window": "T-48h",
    "lineup_confirmed": false,
    "model_provenance": {
      "model_version": "veritas-v2.0",
      "bundle_id": "v20261125_0138-VERITAS-V2-SOCCER-EN_EPL",
      "artifact_sha256": "18eb6bd4dbba186d7f743cd3f465478e9804f9891f6f11d2f08dd8211f747d6f"
    },
    "markets": {
      "1x2": { "home_win": 0.4780, "draw": 0.2597, "away_win": 0.2623 },
      "btts": { "yes": 0.5382, "no": 0.4618 },
      "ou_0_5": { "over": 0.9277, "under": 0.0723 },
      "ou_1_5": { "over": 0.7554, "under": 0.2446 },
      "ou_2_5": { "over": 0.5054, "under": 0.4946 },
      "ou_3_5": { "over": 0.2850, "under": 0.7150 },
      "ou_4_5": { "over": 0.1365, "under": 0.8635 },
      "ou_5_5": { "over": 0.0564, "under": 0.9436 },
      "home_spread_1_5": { "yes": 0.2497, "no": 0.7503 },
      "home_spread_2_5": { "yes": 0.1030, "no": 0.8970 },
      "away_spread_1_5": { "yes": 0.1035, "no": 0.8965 },
      "away_spread_2_5": { "yes": 0.0312, "no": 0.9688 }
    },
    "model_diagnostics": {
      "distribution_family": "dixon_coles_poisson",
      "entropy_score": 0.9614,
      "parameters": {
        "lambda_home_struct": 1.5200,
        "lambda_away_struct": 1.1400,
        "lambda_home_final": 1.5840,
        "lambda_away_final": 1.1120,
        "rho": -0.0405
      }
    },
    "salt": "a8f5f167f44f4964e6c998dee827110c9b120e4a87d63190f45c82e1093ab412"
  },
  "settlement": {
    "actual_result": "HOME",
    "brier_score": 0.4087,
    "home_score": 3,
    "away_score": 1,
    "n_contracts_scored": 14,
    "mean_binary_brier": 0.1464,
    "mean_binary_log_loss": 0.4356,
    "contracts": {
      "home_win": { "p_yes": 0.4780, "outcome": 1, "binary_brier": 0.272484, "binary_log_loss": 0.738145 },
      "home_spread_1_5": { "p_yes": 0.2497, "outcome": 1, "binary_brier": 0.562950, "binary_log_loss": 1.387495 }
    }
  }
}
```

> **Note:** `settlement.contracts` above displays 2 of the 14 scored binary contracts for brevity; `mean_binary_brier` (`0.1464`) and `mean_binary_log_loss` (`0.4356`) are computed across all 14 contracts (`home_win`, `draw`, `away_win`, `btts`, `ou_0_5..ou_5_5`, `home_spread_1_5`, `home_spread_2_5`, `away_spread_1_5`, `away_spread_2_5`).
>
> **Backward Compatibility (`schema_version: "1.0"` & `"2.0"`):** Historical MW1–MW11 records (`schema_version: "1.0"`) and MW12–MW13 `CORE-5` records (`schema_version: "2.0"`, locking `1x2`, `ou_2_5`, and `btts`) remain permanently immutable in their original formats and are automatically detected and verified alongside `"2.1"` 14-contract records by `verify_ledger.py`.

---

## 🔍 Independent Cryptographic Verification

Anyone can independently verify the authenticity and timestamp of any prediction without trust assumptions:

1. **Verify Timestamp Integrity (Zero Hindsight Bias)**
   - Click **History** on any ledger file on GitHub or inspect the Git log. The initial `[COMMIT]` commit timestamp on GitHub's immutable servers is recorded at the `T-48h` pre-kickoff lock window (strictly prior to `kickoff_utc`).

2. **Verify Cryptographic Hash (Zero Tampering)**
   - Extract the `canonical_payload` dictionary from the `REVEALED` JSON.
   - Recursively convert every floating-point value (`isinstance(v, float)`) to its 4-decimal string representation (`f"{v:.4f}"`), matching `verify_ledger.py`'s `compute_canonical_sha256()` canonicalizer.
   - Serialize with lexicographically sorted keys and compact JSON separators (`json.dumps(formatted, separators=(",", ":"), sort_keys=True)`), then compute the UTF-8 SHA-256 hex digest. The result will match `sha256_hash` character-for-character.

3. **Automated Single-Command Verification**
   - Run the zero-dependency verification script (auto-detecting `schema_version: "1.0"`, `"2.0"`, and `"2.1"`) to audit all entries in the repository:

     ```bash
     python3 verify_ledger.py
     ```

---

## 🛡️ Mathematical Standards

* **Upstream Poisson Intensity Residual Stacking (Veritas v2.0)**:
  Stage 1 structural club latent ratings produce baseline goal intensities $(\lambda_H^{\text{struct}}, \lambda_A^{\text{struct}})$. Stage 2 out-of-fold continuous Poisson ensembles apply bounded second-order log-residual refinements ($\delta^{\text{ML}} \in [-0.35, +0.35]$):

$$ \hat{\lambda}_H = \lambda_H^{\text{struct}} \cdot \exp(\delta_H^{\text{ML}}), \quad \hat{\lambda}_A = \lambda_A^{\text{struct}} \cdot \exp(\delta_A^{\text{ML}}) $$

* **Coherent $10 \times 10$ Dixon-Coles 14-Contract Derivative Slicing**:
  All 14 locked binary contracts (`home_win`, `draw`, `away_win`, `btts`, `ou_0_5..ou_5_5`, `home_spread_1_5`, `home_spread_2_5`, `away_spread_1_5`, `away_spread_2_5`) are analytically integrated from the single normalized $10 \times 10$ bivariate Dixon-Coles joint score matrix $M(\hat{\lambda}_H, \hat{\lambda}_A, \rho)$ with zero post-grid probability blending.

* **Binary Proper Scoring Rules (`[0, 1]` Binary Brier & Log-Loss)**:
  Each of the 14 binary contracts is scored once (complements are never double-counted) with probabilities clamped to $[10^{-6}, 1 - 10^{-6}]$ inside binary log-loss:

$$ \text{Binary Brier}_k = (p_k - y_k)^2, \quad \text{Binary Log-Loss}_k = -\bigl(y_k \ln p_k + (1 - y_k) \ln(1 - p_k)\bigr) $$

---

© 2026 Sport Quant LLC. All rights reserved. Cryptographic Audit Protocol.
