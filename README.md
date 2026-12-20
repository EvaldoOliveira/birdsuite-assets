# birdsuite-assets

Binary files that [BirdSuite](https://github.com/EvaldoOliveira/BirdSuite) stations fetch at installation and on a model switch.
They live apart so the code repository stays small; a station downloads only the folder it needs.

| Path | Content | Used by |
|---|---|---|
| `wheels/` | `tflite_runtime` wheels (aarch64 and x86_64, Python 3.9 to 3.13) and `SHA256SUMS` | `scripts/install_helpers.sh` (`get_tf_whl`) |
| `models/BirdNET-Plus_V3.0_Global_10K/` | BirdNET+ V3.0, the final release (BirdSuite factory model): audio and geo-model V3.0.5 (ONNX FP16, BNL build of the BirdNET Live app), one labels table for both, `SHA256SUMS`, the package README, the model licence and the acceptable use policy | `scripts/utils/models.py` (`BirdNETPlusV30`) |
| `models/BirdNET-Plus_V3.0-preview3.1_Global_10K/` | BirdNET+ V3.0 preview 3.1: audio and geo models (ONNX FP16), labels, score blacklist, `SHA256SUMS`, the model licence and the acceptable use policy, from the BirdNET Live app (commit `255acc33`) | `scripts/utils/models.py` (`BirdNETPlusV3`) |
| `drawings/` | Drawings of 11,011 bird species and 91 subspecies forms from the [huashu-bird-sticker](https://github.com/alchaincyf/huashu-bird-sticker) collection by Huashu (Bird Album), copied unchanged as `<Genus_species>.webp`, with `aliases.json` (the names the station uses for birds the collection files under another name), `CREDIT.txt` and the collection's licence; about 670 MB | `scripts/drawings_install.sh` |
| `xc/` | Sonograms of 9,340 species of the BirdNET+ V3 model (the medium sonogram of the best xeno-canto recording of each, Brazilian recordings first), `<Genus_species>.webp` with `index.json` (per species: XC number, recordist, country, quality, licence) and `CREDIT.txt`; about 58 MB | `scripts/xc_install.sh` (species page) |
| `birdbr-upload.txt` | The BirdDB-Br upload destination (empty: no upload) | `scripts/sound_repo_upload.sh` |

Fetch: `scripts/fetch_asset.sh <path-in-repo> <destination>` in BirdSuite (a shallow, sparse clone).

## Licences

Each folder keeps the licence of its authors:

- **BirdNET+ V3 model**: the model weights are licensed under the Apache License 2.0 by the BirdNET team (`MODEL_LICENSE`), and their use is subject to the BirdNET Acceptable Use Policy (`ACCEPTABLE_USE.md`).
- **Drawings**: CC BY 4.0, by Huashu (Bird Album); credit in `drawings/CREDIT.txt`, licence in `drawings/LICENSE-huashu-bird-sticker.md`.
- **xeno-canto sonograms**: each keeps the licence its recordist gave the recording on [xeno-canto](https://xeno-canto.org) (Creative Commons, mostly BY-NC-SA and BY-NC-ND; non-commercial use), named per species in `xc/index.json` with the recordist and the XC number; credit in `xc/CREDIT.txt`.
- **tflite_runtime wheels**: TensorFlow Lite runtime, Apache License 2.0, by the TensorFlow authors.
