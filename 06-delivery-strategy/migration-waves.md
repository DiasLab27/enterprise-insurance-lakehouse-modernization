# Migration Waves

```mermaid
flowchart LR
  W0[W0 Foundation<br/>and reference data] --> W1[W1 Policies<br/>pilot]
  W1 --> W2[W2 Claims]
  W1 --> W3[W3 Customer 360]
  W2 --> W3
  W2 --> W4[W4 Risk]
  W2 --> W5[W5 Fraud]
  W3 --> W5
  W4 --> W6[W6 Regulatory<br/>reporting]
  W2 --> W7[W7 Partner sharing]
  W6 --> D[Final closure]
  W5 --> D
  W7 --> D
```

| Wave | Content | Why here | Exit criterion |
|---|---|---|---|
| W0 | Network, identity, delivery, reference data, reconciliation service | Everything depends on it | POC-1 passed; reference data signed |
| W1 | Policies | Base entity, tests nesting | Parity and rollback rehearsal |
| W2 | Claims | Highest business use; depends on policies | One closing in parallel |
| W3 | Customer 360 | Needs policies and claims; rules likely rebuilt | Owner accepts new definition |
| W4 | Risk | Needs stable claims history | Actuarial sign-off |
| W5 | Fraud | Uses claims and customer; model revalidation | Alerts compared case by case |
| W6 | Regulatory reporting | Highest consequence | Two closings signed |
| W7 | Partner sharing | New access model, partner by partner | Partner test and revocation |

W4 and W5 may overlap. No more than two domains are in dual run at once. W7 is not a domain dual run: it changes access to claims products already signed in W2, and old extracts continue until each partner confirms.

## Order rules

1. Shared reference data first.
2. Producers before consumers.
3. Regulatory last.
4. No cutover from five working days before a monthly closing until its figures are signed. The limit is ten days for a quarterly or annual closing.
5. The Hadoop contract date can force retirement or rehosting, but never skipped reconciliation.

## Legacy retirement by wave

Each wave closes its own jobs and tables after the rollback window. Shared tables stay until their last reader leaves. A monthly report shows retired workloads and capacity really released.
