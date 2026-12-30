# River City Daily: PortWatch

![Bab el-Mandeb Strait visible vessel passages](../../charts/research/2026-12-30-aa212b1a00f411f7.svg)

**Establishes:** The source records 26 vessels/day at its latest observation; 14 finite observations inform this diagnostic window.

**Does not establish:** an approved normal regime, true unobserved traffic, deliverability, or a causal explanation.

**Question:** Does the displacement from descriptive history persist in fresh independent observations with matched coverage and revision state?

**Diagnostic flags:** displaced, regime-unknown, unexplained. Source age: 3 days.

Research attempts this report: 0; retained attempts: 20. Suppressed: [{:id "portwatch/chokepoint4", :reason :cooldown} {:id "portwatch/chokepoint6", :reason :cooldown}].


Retained research: [`portwatch/chokepoint6` failed](../../data/research/research-5cc701950e6edce3d5626fad0746f8b317c693e0c5504676f541bf3df555f187/result.edn); [`portwatch/chokepoint4` completed](../../data/research/research-7c7f2c2f913e782d7c8c4796a53005ba1cea59ca72e42858fa5dc59751939f22/result.edn); [`portwatch/chokepoint6` completed](../../data/research/research-31c98d52cdec5a2aa1538d4d5bd5e450a63f1936f14ea557fc70c4a638b007e6/result.edn); [`portwatch/chokepoint4` completed](../../data/research/research-566a44f95eb516859835cc20274dda06bb3c8aaf0f578e54a7a1ae0141b7408b/result.edn); [`portwatch/chokepoint4` completed](../../data/research/research-810f549809bf4c29de00983cb94c518d176bd6268d3e077b92d672c7f269f82a/result.edn); [`portwatch/chokepoint6` completed](../../data/research/research-d3d0513f4de7573d14ef1edf9d2ad9b9c758a97da464e59c0e24ebd7af47b6de/result.edn).

Literature metadata supplies leads, not verified experimental findings. Null searches remain valid; failed searches remain failures. Proposed indicators/tests do not modify production definitions. Foresight/Clio event admission is explicitly pending.

Generated: `2026-12-30T19:40:10.253561155Z`

Source coverage through: `2026-12-27`

## Status

| Chokepoint | Date | Visible vessels | Prior-year median | Deviation | Baseline n |
|---|---:|---:|---:|---:|---:|
| Bab el-Mandeb Strait | 2026-12-27 | 26 | 51.0 | -49.0% | 7 |
| Strait of Hormuz | 2026-12-27 | 3 | 66.0 | -95.5% | 7 |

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
