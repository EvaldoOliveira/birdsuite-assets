# birdnet-assets

Binary files BirdnetPi++ stations fetch at install time and on a model switch,
served over git/ssh from the local Gitea so no station downloads anything from GitHub.

| Path | Content | Used by |
|---|---|---|
| `wheels/` | `tflite_runtime` wheels (aarch64/x86_64, Python 3.9–3.13) + `SHA256SUMS` | `scripts/install_helpers.sh` (`get_tf_whl`) |
| `drawings/` | Drawings of 11,011 bird species (plus 91 subspecies forms) for the Now page: the [huashu-bird-sticker](https://github.com/alchaincyf/huashu-bird-sticker) collection by Huashu (Bird Album), CC BY 4.0, copied unchanged into one flat folder `<Genus_species>.webp`, with `aliases.json` (the names the station uses for birds the collection files under another name; made by the fork's `tools/drawings_aliases.py`), `CREDIT.txt` and the collection's licence; about 670 MB | `scripts/drawings_install.sh` |
| `models/BirdNET-Plus_V3.0-preview3.1_Global_10K/` | BirdNET+ V3.0 preview 3.1 model pair (audio + geo ONNX FP16), labels, score blacklist + `SHA256SUMS` — from the BirdNET Live app at commit `255acc33` | `scripts/utils/models.py` (`BirdNETPlusV3`) |

Fetch: `scripts/fetch_asset.sh <path-in-repo> <destination>` in the fork (shallow, sparse clone).
The BirdNET models keep their own licence (CC BY-NC-SA 4.0).
The drawings keep theirs (CC BY 4.0, credit in `drawings/CREDIT.txt`).
