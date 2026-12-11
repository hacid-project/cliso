# OOPS! report of CliSO 3.1.0

[`oops-cliso-3.1.0.xml`](oops-cliso-3.1.0.xml): the response of the [OOPS!](https://oops.linkeddata.es/) REST
service (all pitfalls, 2026-12-11) on `cliso.owl` of version 3.1.0, with the import of VDS replaced by the content of
VDS 2.3.0 (the service does not load that import); DUL is loaded by the service.

**On the terms of CliSO, the result is identical to that of 3.0.2:** no critical pitfall; P30 (equivalent classes
not declared) on `cliso:Projection` and `cliso:Aggregation`, false positives due to similar names (`dul:Project`,
`dul:Collection`); the suggestion of making `cliso:causesPhenomenaOfType` and its inverse transitive, left open. The
36 terms added in 3.1.0 raise no pitfall. The other pitfalls concern DUL and VDS, and are those of their own reports.
