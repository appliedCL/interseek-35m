# InterSeek 35M B128-E10 results

The batch-128 run completed all ten epochs and 12,750 optimiser updates on
17 November 2026. The released model is the checkpoint at update **6,375**,
selected by the highest validation AUROC after epoch 5.

| Checkpoint | Validation pairs | AUROC | Average precision | MCC |
| --- | ---: | ---: | ---: | ---: |
| Selected, update 6,375 | 59,260 | 0.6543 | 0.6593 | 0.2262 |
| Final, update 12,750 | 59,260 | 0.6476 | 0.6542 | 0.2172 |

The selected checkpoint's validation-MCC threshold is `0.634100615978241`.
These are development results used for selection. Held-out human Intra2 and
independent D-SCRIPT yeast tests have not been evaluated for this variant.

## Training

The model starts from Meta's pretrained `facebook/esm2_t12_35M_UR50D`.
All encoder layers and the CLS interaction head are fine-tuned, with binary
cross-entropy plus masked language modelling weighted by 0.1.

| Setting | Value |
| --- | --- |
| Seed | 17 |
| Epochs | 10 |
| Training / validation pairs | 163,192 / 59,260 |
| Effective batch | 128 pairs: microbatch 4, accumulation 32 |
| Encoder / head learning rate | 2e-5 / 1e-4 |
| Weight decay / warm-up | 0.01 / 100 updates |
| Context / views | 1,024 tokens / at most 2 |
| Hardware / precision | NVIDIA H100 PCIe / BF16 |
| PyTorch / Transformers | 2.8.0+cu128 / 5.12.1 |

The training and validation fingerprints exactly match the original B16-E3
experiment. Both preserve the Bernett HIPPIE-derived Intra1 training and Intra0
validation splits with the corrected version-4 sequences. See the
[evaluation protocol](evaluation.md) for the source files and data limitations.

## Comparison and limitations

The original B16-E3 run achieved validation AUROC 0.6532296301704599; this run
achieved 0.654300940078951, a difference of about 0.0011. This single-seed
comparison changes both batch size and training duration and does not establish
a statistically reliable improvement or better held-out performance. The final
epoch scored below the selected checkpoint, so the release uses epoch 5.

Scores have not been established as calibrated probabilities of physical
binding. Sampled negative pairs, dataset biases, possible ESM-2 pretraining
exposure, and bounded coverage of long sequences limit interpretation. Matched
baselines, additional seeds, held-out testing and experimental validation remain
necessary.

## Release and records

[Weights and matching inference package](https://huggingface.co/appliedCL/interseek-35m-b128-e10).
The original B16-E3 release remains at
[appliedCL/interseek-35m](https://huggingface.co/appliedCL/interseek-35m).

- [Training configuration and provenance](../results/esm2-35m-b128-e10/run.json).
- [Checkpoint selection and exact validation metrics](../results/esm2-35m-b128-e10/selection.json).
- [All validation passes](../results/esm2-35m-b128-e10/validation-history.json).

The inference release includes safetensors weights and no optimiser state.
The selected and final full checkpoints were separately recovered and their
SHA-256 digests verified after the training instance powered off.
