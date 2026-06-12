# Raw files for Belopsem

## About
This repository contains the raw files used to create Belopsem: the Benchmark of low-resource languages for parallel sentence mining.
The actual benchmark is in [this repository](https://github.com/shuokabe/Belopsem).

The `raw_data` folder contains the original datasets (with some minor adjustments) to create our corpora. It namely consists of two monolingual corpora and a parallel corpus (split into two files per language).

As of May 2026, we have the following language pairs for Belopsem_1:
- Occitan–Spanish (`oci-es`)
- Upper Sorbian–German (`hsb-de`)
- Chuvash–Russian (`chv-ru`)

## Licence
Please note that each dataset has a different licence:
- Leipzig corpora (monolingual data for `oci`, `es`, `de`, `chv`, `ru`): CC BY
- Wikimedia parallel corpus from OPUS (for `oci-es`): CC BY-SA
- Chuvash–Russian parallel data from the WMT Shared Task: CC0 
- WMT Shared Task data for Upper Sorbian–German (parallel and monolingual `hsb`): CC BY-NC-SA. 
