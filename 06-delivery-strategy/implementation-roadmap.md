# Implementation Roadmap

Indicative calendar under the assumptions of the [playbook](from-scratch-playbook.md).

```mermaid
gantt
  title Illustrative roadmap in months
  dateFormat YYYY-MM-DD
  axisFormat M%m
  section Prepare
  Discovery           :a1, 2030-01-01, 60d
  Foundation          :a2, 2030-02-15, 75d
  section Waves
  W1 Policies         :b1, 2030-04-15, 90d
  W2 Claims           :b2, 2030-07-01, 105d
  W3 Customer 360     :b3, 2030-09-15, 75d
  W4 Risk             :b4, 2030-10-15, 90d
  W5 Fraud            :b5, 2030-12-01, 75d
  W7 Partner sharing  :b7, 2030-11-01, 60d
  W6 Regulatory       :b6, 2031-01-15, 210d
  section Close
  Final closure       :c1, 2031-08-13, 60d
```

The year is fictitious. Duration is about 21 to 22 months, driven by closing cycles more than by effort. The regulatory wave lasts 210 days because two **quarterly** closings must run in parallel. With monthly closings only, it could be two months shorter.

## Milestones

| Milestone | Evidence | If missed |
|---|---|---|
| Inventory signed | Owner for 95 % of reads | Extend discovery; do not start waves |
| Foundation accepted | Rebuild and secret scan | Delay real data |
| Pilot cutover | Signed parity, rollback drill | Review method before claims |
| Half of domains moved | Capacity really released | Review business case |
| Regulatory cutover | Two closings | Keep legacy for reports |
| Closure | No read for a cycle, restore drill | Extend archive access |

## Critical path

Legal review, reconciliation signatures and the closing calendar. Adding engineers does not shorten them.
