# Practical QEC decoding with neutral-atom loss

Code and trained models for *Practical Quantum Error Correction Decoding with
Neutral-Atom Loss* (R. Liu, Z. Mann, L. Tecot, M. Ma, C.-J. Hsieh, H.-Y. Huang,
A. Bhardwaj, [arXiv:2612.30843](https://arxiv.org/abs/2612.30843), 2026).

- **[QEC-BLT](https://github.com/caltech-practical-qec/QEC-BLT)**: the paper's
  decoders (loss-aware belief propagation, the ML decoders, and BLT, which
  combines them), their evaluation, and the scripts that reproduce the paper's
  results.
  The trained models are in its release
  [v0.1.0](https://github.com/caltech-practical-qec/QEC-BLT/releases/tag/v0.1.0).
- **[QEC-Atom](https://github.com/caltech-practical-qec/QEC-Atom)**: the
  simulation library: codes, memory circuits, neutral-atom noise with atom
  loss, and samplers. QEC-BLT includes it as a submodule.

Start with QEC-BLT:

```bash
git clone --recurse-submodules https://github.com/caltech-practical-qec/QEC-BLT.git
```

then follow its README.

For academic and other non-commercial use: see each repository's `LICENSE`.
