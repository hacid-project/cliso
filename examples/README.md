# Examples and competency questions of CliSO 3.1

| File | Content |
|:--|:--|
| [`heat-risk.ttl`](heat-risk.ttl) | The risk of heat for the older residents of a local authority: types of hazard, impact, asset and vulnerability; the asset and its vulnerabilities; the impact of the July 2022 heatwave; two risks (2060s under RCP8.5, global warming of 2 °C), the request and the assessment |
| [`observations.ttl`](observations.ttl) | Observational datasets (station series, a gridded analysis, a reanalysis), a phenomenon they record, the baseline of an anomaly, a bias correction, and an index that quantifies a recurring phenomenon |
| [`cqs/`](cqs/) | SPARQL queries of the competency questions CQ24–CQ35 (numbering of the CliSO paper; CQ1–CQ23 are verified on the CCKG) |
| [`run_cqs.py`](run_cqs.py) | Runs the queries on the examples, with DUL, VDS and CliSO and their OWL 2 RL closure |
| [`cq-results.md`](cq-results.md) | The results |

The hazard type *Heatwave*, the index TR and the MIP variables are those of the
[Climate Change Knowledge Graph](https://w3id.org/climate-change-kg); the other entries, under
`https://example.org/cliso-examples/`, are illustrative. Datasets are simplified: in the CCKG, projections have
their full lineage and coverage.

```bash
pip install rdflib owlrl
python3 examples/run_cqs.py            # loads VDS from https://w3id.org/vds; or --vds <path to vds.owl>
```

The script exits with an error if a query has no result. The examples are also consistent with DUL, VDS 2.2.0 and
CliSO 3.1.0 for HermiT (checked on 2026-12-11).
