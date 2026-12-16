# River City Daily: PortWatch

![Bab el-Mandeb Strait visible vessel passages](../../charts/research/2026-12-16-31b61cb589aa6d81.svg)

**Establishes:** The source records 24 vessels/day at its latest observation; 14 finite observations inform this diagnostic window.

**Does not establish:** an approved normal regime, true unobserved traffic, deliverability, or a causal explanation.

**Question:** Does the displacement from descriptive history persist in fresh independent observations with matched coverage and revision state?

**Diagnostic flags:** displaced, regime-unknown, unexplained. Source age: 3 days.

Research attempts this report: 0; retained attempts: 16. Suppressed: [{:id "portwatch/chokepoint4", :reason :cooldown} {:id "portwatch/chokepoint6", :reason :cooldown}].


Retained research: [`portwatch/chokepoint6` failed](../../data/research/research-672326ab9719fbbc9282d97885adef6e4a6093c19c332a1d1a2c9c5f51c09f9b/result.edn); [`portwatch/chokepoint4` failed](../../data/research/research-9db8493aa859024651b6ed1effa574698cd984c772b5ef3a77c581365f2b4823/result.edn); [`portwatch/chokepoint4` completed](../../data/research/research-b7a64ce8b003db3d8e2855579243fc6c0feb607bcb54349fdf89f9b7d6209410/result.edn); [`portwatch/chokepoint6` failed](../../data/research/research-e8898fd861879aa77d9547fc0a1231b5c90a57b1c3a8a1e547e7ea02dd80192d/result.edn); [`portwatch/chokepoint6` failed](../../data/research/research-5cc701950e6edce3d5626fad0746f8b317c693e0c5504676f541bf3df555f187/result.edn); [`portwatch/chokepoint4` completed](../../data/research/research-7c7f2c2f913e782d7c8c4796a53005ba1cea59ca72e42858fa5dc59751939f22/result.edn).

Literature metadata supplies leads, not verified experimental findings. Null searches remain valid; failed searches remain failures. Proposed indicators/tests do not modify production definitions. Foresight/Clio event admission is explicitly pending.

Generated: `2026-12-16T06:00:06.538763199Z`

Source coverage through: `2026-12-13`

## Status

| Chokepoint | Date | Visible vessels | Prior-year median | Deviation | Baseline n |
|---|---:|---:|---:|---:|---:|
| Bab el-Mandeb Strait | 2026-12-13 | 24 | 57.0 | -57.9% | 7 |
| Strait of Hormuz | 2026-12-13 | 1 | 64.0 | -98.4% | 7 |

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
