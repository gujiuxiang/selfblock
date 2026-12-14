<div align="center">

<h1>Self-Block Diffusion for Sequence Modeling</h1>

<p><strong>Chunk-local context and shared final-layer keys and values for block diffusion language models.</strong></p>

<p>Jiuxiang Gu<sup>1</sup> · Wenzhuo Xu<sup>2</sup> · Jing Shi<sup>1</sup> · Jason Kuen<sup>1</sup></p>

<p><sup>1</sup> Adobe Research &nbsp;·&nbsp; <sup>2</sup> Carnegie Mellon University</p>

<p><a href="paper.pdf"><strong>Technical Report (PDF)</strong></a> &nbsp;·&nbsp; <a href="https://gujiuxiang.github.io/selfblock/">Project Page</a></p>

</div>

[![KV reads and gradient paths for Transformer, LastKV, BD3LM, and SelfBlock](figures/architecture.webp)](figures/architecture.webp)

**Figure 1. Architecture.** Solid arrows show KV reads, and dashed arrows show where gradients flow.

## Overview

Block diffusion denoises tokens in parallel within each block and generates blocks sequentially. SelfBlock changes how the denoiser accesses earlier tokens, using two sources of attention keys and values (KV).

- **Nearby history.** A chunk-local context encoder supplies clean KV for completed blocks in the current chunk and for the preceding chunk.
- **Distant history.** During generation, all reader layers share the final-layer KV computed just before each earlier block’s final reveal.

In the reported experiments, SelfBlock retained more history and achieved lower held-out denoising loss than BD3LM at a tight cache budget. BD3LM achieved lower loss at the largest budgets tested.

## Attention Masks

[![Attention masks for BD3LM, LastKV, and SelfBlock, with masked positions in gray](figures/attention-masks.webp)](figures/attention-masks.webp)

**Figure 2. Attention masks.** SelfBlock’s clean writer operates within each chunk. Its noisy reader combines nearby clean KV with shared final-layer KV from older chunks. Gray cells are masked.

## Citation

If you use or build on this work, please cite the paper.

```bibtex
@misc{gu2026selfblock,
  title  = {Self-Block Diffusion for Sequence Modeling},
  author = {Gu, Jiuxiang and Xu, Wenzhuo and Shi, Jing and Kuen, Jason},
  year   = {2026},
  note   = {Technical report},
  url    = {https://github.com/gujiuxiang/selfblock}
}
```
