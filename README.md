# Raw files for Belopsem

## About
This repository contains the raw files used to create Belopsem: the Benchmark of low-resource languages for parallel sentence mining.
The actual benchmark is in [this repository](https://github.com/shuokabe/Belopsem).

The `raw_data` folder contains the original datasets (with some minor adjustments) to create our corpora. It namely consists of two monolingual corpora and a parallel corpus (split into two files per language).

As of June 2026, we have the following language pairs:
- For Belopsem_1:
    - Occitan–Spanish (`oci-es`)
    - Upper Sorbian–German (`hsb-de`)
    - Chuvash–Russian (`chv-ru`)
- For Belopsem_France:
    - Breton–French (`bre-fr`)
    - Corsican–French (`cos-fr`)
    - Basque–French (`eus-fr`)
    - Alsatian–French (`gsw-fr`)
    - Occitan–French (`oci-fr`)
    - Picard–French (`pcd-fr`)

## Licence
Please note that each dataset has a different licence:
- Leipzig corpora (monolingual data for `oci`, `es`, `de`, `chv`, `ru`, `bre`, `fr`, `cos`, `eus`, `gsw`, `pcd`): CC BY
- Wikimedia parallel corpus from OPUS (for `oci-es`, `oci-fr`): CC BY-SA
- Chuvash–Russian parallel data from the WMT Shared Task: CC0 
- WMT Shared Task data for Upper Sorbian–German (parallel and monolingual `hsb`): CC BY-NC-SA
- OfisPublik parallel corpus (for `bre-fr`): GNU GPL
- Wikimedia and Tatoeba parallel corpus from OPUS (for `cos-fr`): CC BY-SA
- Alsatian–French parallel corpus (for `gsw-fr`): CC BY-NC-SA
- Tatoeba and Wikimedia parallel corpus from OPUS (for `pcd-fr`): CC BY-SA.
