# Hawkes kernel estimation from overlapping window counts

Replication data for the Letter by Nam Anh Le (National Economics University). The files contain simulation losses, fitted rates, decoder checks, experiment settings, and summaries from the photon time-tag replay.

| Directory | Contents |
| --- | --- |
| `matched_estimator_extension/` | Paired losses for the fixed layouts in Table I |
| `design/` | Configuration of the five models used in Table I |
| `concurrency_extension/` | Results and schedules for the concurrency comparison |
| `sliding_extension/` | Fixed-budget sliding-window decoder results |
| `rate_sim/` | Losses, fitted rates, and decoder stress-test results |
| `data/` | Derived photon replay results and input checksums |

Original photon time tags: [Banner et al., source repository](https://github.com/pbanner/Photon-Number-Reconstruction/tree/1b440f2a32fbba86f57b82607e4b5f497284d95a). [Source article](https://doi.org/10.1364/OPTICAQ.504308).
