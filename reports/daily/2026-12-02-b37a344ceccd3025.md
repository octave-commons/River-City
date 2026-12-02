# River City Daily: PortWatch

![Bab el-Mandeb Strait visible vessel passages](../../charts/research/2026-12-02-b37a344ceccd3025.svg)

**Establishes:** The source records 23 vessels/day at its latest observation; 14 finite observations inform this diagnostic window.

**Does not establish:** an approved normal regime, true unobserved traffic, deliverability, or a causal explanation.

**Question:** Does the displacement from descriptive history persist in fresh independent observations with matched coverage and revision state?

**Diagnostic flags:** displaced, regime-unknown, unexplained. Source age: 3 days.

Research attempts this report: 0; retained attempts: 12. Suppressed: [{:id "portwatch/chokepoint4", :reason :cooldown} {:id "portwatch/chokepoint6", :reason :cooldown}].


Retained research: [`portwatch/chokepoint6` failed](../../data/research/research-85f9de66476d67ba0644bd693d04c7f1e3bb868506a0df63c418444490573fea/result.edn); [`portwatch/chokepoint4` completed](../../data/research/research-cdb7f1cf080de1d2104e9eb67e684fbd384ca28e1d19458e4c042deadb97b672/result.edn); [`portwatch/chokepoint6` failed](../../data/research/research-03b5c836653aa4f4d0e01134328215398bc342f9f52401c40c08fe95fc2a51f7/result.edn); [`portwatch/chokepoint4` completed](../../data/research/research-b36a1df295490427a04d04d6ca47b9fa2fff40e5d21348a4b5dab123cf6f4b92/result.edn); [`portwatch/chokepoint6` failed](../../data/research/research-672326ab9719fbbc9282d97885adef6e4a6093c19c332a1d1a2c9c5f51c09f9b/result.edn); [`portwatch/chokepoint4` failed](../../data/research/research-9db8493aa859024651b6ed1effa574698cd984c772b5ef3a77c581365f2b4823/result.edn).

Literature metadata supplies leads, not verified experimental findings. Null searches remain valid; failed searches remain failures. Proposed indicators/tests do not modify production definitions. Foresight/Clio event admission is explicitly pending.

Generated: `2026-12-02T10:59:45.361605589Z`

Source coverage through: `2026-11-29`

## Status

| Chokepoint | Date | Visible vessels | Prior-year median | Deviation | Baseline n |
|---|---:|---:|---:|---:|---:|
| Bab el-Mandeb Strait | 2026-11-29 | 23 | 60.0 | -61.7% | 7 |
| Strait of Hormuz | 2026-11-29 | 3 | 58.0 | -94.8% | 7 |

## Stable artifacts

- Projection: [`projections/portwatch/latest.edn`](../../projections/portwatch/latest.edn)
- JSON projection: [`projections/portwatch/latest.json`](../../projections/portwatch/latest.json)
- Passage chart: [`charts/portwatch/passage-vs-history.vl.json`](../../charts/portwatch/passage-vs-history.vl.json)
- Deviation chart: [`charts/portwatch/deviation-from-history.vl.json`](../../charts/portwatch/deviation-from-history.vl.json)
- Vessel mix chart: [`charts/portwatch/cargo-mix.vl.json`](../../charts/portwatch/cargo-mix.vl.json)
- Map spec: [`charts/portwatch/map.vl.json`](../../charts/portwatch/map.vl.json)
- GeoJSON: [`maps/portwatch/latest.geojson`](../../maps/portwatch/latest.geojson)

## Interpretation constraints

- The baseline is the same calendar day across all prior available years, shown as median and IQR. It is descriptive and provisional, not an approved normal-regime policy. See issue #3.
- This repository snapshot is directly derived from the upstream source. Clio/Foresight event hosting remains the intended canonical ledger path; the manifest marks this snapshot as not yet ledger-backed.
- Missing or dark traffic is not converted into zero. Source revisions should be retained by the eventual Clio history.
