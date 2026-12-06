---
license: cc-by-4.0
language:
- en
pretty_name: GLP-1 Label Adverse Reactions (Wegovy and Zepbound)
size_categories:
- n<1K
tags:
- glp-1
- semaglutide
- tirzepatide
- side-effects
- drug-labels
- tabular
configs:
- config_name: adverse_reactions
  default: true
  data_files:
  - split: train
    path: mornie-glp1-label-adverse-reactions-2026-12.csv
---

# GLP-1 Label Adverse Reactions (Wegovy and Zepbound)

The adverse reactions reported in adults in the weight-reduction trials of the current U.S. prescribing information for Wegovy (semaglutide 2.4 mg injection) and Zepbound (tirzepatide 5 mg, 10 mg and 15 mg), with the placebo rate next to each, plus the share of patients who stopped treatment because of adverse reactions.

- **Version:** 2026.12, released 2026-12-06
- **Coverage:** Wegovy Table 3 (19 reactions; label revised June 2026) and Zepbound Table 1 (16 reactions; label revised November 2026): 108 rows
- **Sources:** the labels on DailyMed (National Library of Medicine), checked row by row against the FDA label PDFs (Drugs@FDA). Read 2026-12-06.
- **Publisher:** Mornie Health Inc ([mornie.health](https://mornie.health/)). More open data: [mornie.health/research/glp-1-data](https://mornie.health/research/glp-1-data)
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) for this compilation.

> **Important.** These rates come from clinical trials of FDA-approved Wegovy and Zepbound. Compounded semaglutide and tirzepatide are not FDA-approved, and their safety, effectiveness and quality are not reviewed by the FDA, so these rates may not apply to them. Rates from different trials are not directly comparable. This is not medical advice: talk with your provider about side effects. Mornie sells compounded semaglutide and tirzepatide.

## Columns

| Column | Meaning |
|---|---|
| `product`, `active_ingredient` | Wegovy (semaglutide) or Zepbound (tirzepatide) |
| `label_table` | The label table the row comes from (see Sources for the trials each table pools); discontinuation rates come from the text of section 6.1 |
| `measure` | `adverse_reaction` (reported in at least 2% of treated patients and more often than with placebo) or `discontinued_due_to_adverse_reactions` |
| `reaction` | Adverse reaction as named in the label |
| `arm`, `arm_n` | Placebo or the dose, and the number of patients in that column |
| `percent_as_printed` | The percentage exactly as printed (for example `<1`) |
| `percent` | The same number as a value; empty when the label prints a range such as `<1` |
| `grouped_terms` | What a grouped term includes, summarized from the label's footnote |
| `label_revised` | Revision month of the label read (YYYY-MM) |

```python
from datasets import load_dataset
ae = load_dataset("Morniehealth/glp1-label-adverse-reactions", split="train")
```

## Sources

| Product | Table | Trials pooled | Label read | Checked against |
|---|---|---|---|---|
| Wegovy | Table 3: adverse reactions (2% or more and more than placebo) in adults treated with Wegovy 2.4 mg injection for weight reduction | 3 randomized, double-blind, placebo-controlled trials, up to 68 weeks (placebo N=1,261; Wegovy N=2,116) | [DailyMed, revised June 2026](https://dailymed.nlm.nih.gov/dailymed/drugInfo.cfm?setid=ee06186f-2aa3-4990-a760-757579d8f77b) | [FDA label PDF, Reference ID 5819850](https://www.accessdata.fda.gov/drugsatfda_docs/label/2026/218316s007lbl.pdf) |
| Zepbound | Table 1: adverse reactions (2% or more and more than placebo) in the weight reduction and long-term maintenance trials | Study 1 and Study 2, randomized, double-blind, placebo-controlled, up to 72 weeks (placebo N=958; 5 mg N=630; 10 mg N=948; 15 mg N=941) | [DailyMed, revised November 2026](https://dailymed.nlm.nih.gov/dailymed/drugInfo.cfm?setid=487cd7e7-434c-4925-99fa-aa80b1cc776b) | [FDA label PDF](https://www.accessdata.fda.gov/drugsatfda_docs/label/2026/217806Orig1s050lbl.pdf) |

## Notes

- Labels are updated from time to time; check `label_revised` and the current label before relying on a figure.
- The tables list reactions reported in at least 2% of patients and more often than with placebo; rarer but serious risks (for example pancreatitis, gallbladder disease and the boxed warning on thyroid C-cell tumors) are described in the label's warnings, not in these tables.

## Citation

```
Mornie Health Inc. (2026). GLP-1 Label Adverse Reactions, version 2026.12 [Data set]. Hugging Face. https://huggingface.co/datasets/Morniehealth/glp1-label-adverse-reactions
```

Corrections: care@mornie.health.
