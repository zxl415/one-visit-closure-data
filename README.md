# One-Visit Closure: T25 Synthetic Reproducibility Data

**Creators:** Xiaolong Zheng and Anfeng Liu. **Version:** 1.0.0.

This dataset contains seven synthetic inputs and outputs used to check finite binary privacy-budget examples in *One-Visit Closure of Terminal Posterior Laws near Net Saturation under Pooled Output Charging*. It contains no observations of people or real-world data. The files are unchanged from the T25 electronic supplement; this release does not include the manuscript or verification code.

| File | Contents |
|---|---|
| `synthetic_instances.csv` | Synthetic parameter combinations and risk comparisons. Blank fields denote values not computed or not certified, as indicated by the column headers. Sampled risks are not exact optima. |
| `closure_diagnostics.json` | First-crossing diagnostics and a normalized witness gain. |
| `conjunction_certificate.json` | Fixed squared-error conjunction parameters and rational risk bounds. |
| `conjunction_fixed_slabs.json` | Dyadic slab endpoints and rational slope numerators for the fixed conjunction certificate. Use `scale_bits` and `slope_denominator` to decode them. |
| `identity_diagnostic.json` | Finite first-crossing identity examples and a limiting one-visit channel. |
| `output_charge_channels.json` | Explicit synthetic channel families with rational probabilities and risk comparisons. |
| `value_tier_channels.json` | Exact four-state channel and payoff examples. The incremental witness gives an attainable lower bound, not an optimal output-charged value. |

JSON keys record the state order, prior, and units where applicable. Fraction strings such as `1/4` preserve exact rational values. The CSV has a header row and uses commas as delimiters.

**Suggested attribution:** Xiaolong Zheng and Anfeng Liu, *One-Visit Closure: T25 Synthetic Reproducibility Data*, version 1.0.0. Cite the versioned release or its archival DOI once assigned. See [LICENSE.md](LICENSE.md) for reuse terms.
