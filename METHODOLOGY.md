# Methodology

## Evidence and identity

Records use published or deposited measurements from *Mus musculus* (NCBI taxon 10090). Inclusion requires evidence for the stated specimen, chemical identity and biological origin. Cell line records retain the observed lineage. Identities are recorded at the supported structure, constitution, lipid chain composition or lipid sum composition.

## Neutral mass and phase

`Neutral Mass` is the calculated neutral monoisotopic mass in daltons, rounded to eight decimal places. `Compound Id` is `MMU-` followed by the first 28 uppercase SHA-256 hexadecimal characters of the taxon ID, identity level, identity key and formula joined with pipes. `Same Neutral Mass Count` counts exact matches to the exported neutral mass within the same CSV, including the current row.

Phase preferences guide searches of separately pooled MTBE-rich and aqueous-rich fractions from a two-pass cold extraction. They use lipid class, charge and structure descriptors where available. RDKit, Open Babel and CDK supply descriptors for records with supported reference graphs. 
## CSV verification

Each UTF-8 CSV has 61 fields and begins with `Neutral Mass` and `Compound Id`. Formula and ID checks covered every entry. Excel reproduced all exported masses and identifiers. [Waters MetaScope format](https://www.nonlinear.com/progenesis/qi/v1.0/faq/compound-search-metascope.aspx)
