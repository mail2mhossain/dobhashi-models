# dobhashi-models

Model files downloaded by [Dobhashi](https://github.com/mail2mhossain), a Windows app that dubs video from English into Bengali. Each model is a GitHub release; the app downloads its files from the release and checks them against a SHA-256 it knows.

## coqui-bn-male-v1: Coqui Bengali male voice

| File | Bytes | SHA-256 |
| --- | --- | --- |
| `model.onnx` | 114,188,877 | `8853ba92fdb07323eedbd402b2ac1a6351e2f1a87b0ae8d3bb01c0aaf397a9fa` |
| `tokens.txt` | 679 | `73e4813ee6a770f400c8488057c18e72e533e674b70a8a2c2652ddc320b9fbdf` |

- **What it is:** a single-speaker Bengali male voice (VITS), 22.05 kHz, reading Bengali letters directly.
- **Source:** Coqui TTS's model list, `tts_models/bn/custom/vits_male`, made by [@mobassir94](https://github.com/mobassir94) ([comprehensive-bangla-tts](https://github.com/mobassir94/comprehensive-bangla-tts)).
- **Changes:** none to the weights. The checkpoint was exported to ONNX with Coqui's own `Vits.export_onnx`, and sherpa-onnx metadata (`model_type=vits`, `frontend=characters`, token ids) plus `tokens.txt` were added so [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) can run it.
- **Licence:** Apache License 2.0, as listed by Coqui TTS for this model. See [LICENSE](LICENSE).
