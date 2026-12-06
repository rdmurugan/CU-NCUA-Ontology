# CU-NCUA-Ontology

A free semantic layer and ontology for U.S. credit union Call Report (NCUA Form 5300) data. It covers 60 quarters, from September 2011 to June 2026.

## What is in it

| Item | Count |
|---|---|
| Tables | 24 |
| Columns, each with a description and sample values | 2,997 |
| Business terms | 24 |
| Relationships between terms | 45 |

The terms include Credit Union, Branch, ATM Location, Trade Name, Call Report Account, CUSO Investment, Investment Securities By Type, Derivatives Outstanding, Risk Based Capital Weight and Unfunded Commitment.

It also has certified definitions for common measures, among them Current Charter Number, Branch Count, CUSO Investments, Delinquency Rate, Efficiency Ratio, Loan-to-Share Ratio, Net Worth Ratio, Return on Assets and Total Cash.

Three definitions cover CECL (current expected credit losses):

- **Allowance for Credit Losses on Loans** adds the pre-CECL allowance and the CECL allowance. A credit union files one or the other.
- **Credit Loss Expense** adds the pre-CECL provision and the CECL credit loss expense, year to date. Some credit unions file both in their adoption year.
- **Adopted CECL** reads the adoption flag. NCUA names it an early-adoption indicator, but from 2023 every adopter files 1.

## Files

| File | Format |
|---|---|
| `model.yaml` | Native NVIDIA Auto Ontology model (data layer, semantic layer, zones) |
| `ossie/semantic_model.yaml` | Apache Ossie semantic model |
| `ossie/ontology.yaml` | Apache Ossie ontology |
| `ossie/mapping.yaml` | Apache Ossie mapping from the ontology to tables and columns |

## How to use it

- **Auto Ontology:** load the files through the model-interchange import in [NVIDIA Auto Ontology](https://github.com/NVIDIA/auto-ontology). Then point it at your own database that holds the Call Report tables.
- **Other tools:** read the Ossie files. They are plain YAML.

The files describe the data. They do not contain the data. You load the Call Report tables yourself.

## Credit

Built with [NVIDIA Auto Ontology](https://github.com/NVIDIA/auto-ontology), which is licensed under Apache-2.0. The `ossie/` files follow the Apache Ossie format.

## Notes

- The column descriptions are AI-assisted. Check them against the official Call Report instructions before you rely on them.
- This project is not affiliated with or endorsed by NCUA or NVIDIA.
- The files are provided as is, without warranty.

## License

Apache-2.0. Copyright 2026 Durai Rajamanickam. See [LICENSE](LICENSE).
