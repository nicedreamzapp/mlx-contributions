# mlx-contributions

This is where I keep track of the code I write for MLX, Apple's open source framework for running machine learning on Apple silicon. When a new model comes out that MLX can't load yet, I write the support for it, test it against the original reference code, and send it upstream so anyone on a Mac can run it locally.

I find these gaps with a watcher I built that checks every new model that gets published against what MLX can actually run. Everything is tested on a 128 GB M5 MacBook Pro.

## Contributions

| PR | Repo | What it does | Status |
|---|---|---|---|
| [#1710](https://github.com/ml-explore/mlx-lm/pull/1710) | ml-explore/mlx-lm | Adds Muse Glimmer text model support, so Glimmer loads and runs in mlx-lm | Merged into Apple's MLX, Aug 25 2026 |
| [#2128](https://github.com/ml-explore/mlx-lm/pull/2128) | ml-explore/mlx-lm | qwen4_exp: accepts the indexed_attention layer type that transformers now writes for Qwen 4, so those configs load instead of crashing | Submitted Nov 30 2026, in review |
| [#2856](https://github.com/Neywa-Labs/mlx-vlm/pull/2856) | Neywa-Labs/mlx-vlm | Same indexed_attention fix for the vision language side | Merged into mlx-vlm, Nov 30 2026 |
| ERNIE 5.5 | ml-explore/mlx-lm | Support for Baidu's ERNIE 5.5, a 300 billion parameter model | Built and tested, coming next |

## How each one is checked

Every port gets compared against the reference implementation before it goes up. For the Qwen 4 fix, a tiny random Qwen4Exp run through transformers and through the patched MLX matched logits to within about 1e-6, matched the top token 100% of the time, and produced 30 out of 30 identical greedy tokens, while unpatched main fails to load it. For ERNIE 5.5, a tiny model matches the reference within 5e-6 and all 140,457 tensors in the real checkpoint map over.

mlx-lm lets newer contributors have one open PR at a time, so ERNIE 5.5 goes up once #2128 is through review.

More of my software: https://nicedreamzwholesale.com/software/

Write-up: https://nicedreamzwholesale.com/software/mlx-contributions/

Article: https://nicedreamzwholesale.com/software-news/getting-new-models-running-on-macs-the-day-they-come-out/
