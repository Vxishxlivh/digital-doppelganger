Here's a solid README for your project:

---

# Digital Doppelganger Pipeline
**BlackBox Hackathon | Team: Data Gamblers**

## Overview
Given a person's survey answers, predict how they'd respond to unseen questions — building a "digital doppelganger" that mimics individual survey behavior.

## Results
| Run | Method | Correlation | Accuracy |
|-----|--------|-------------|----------|
| 1 | Fine-tuned LLaMA-3-8B | -0.002 | 47.9% |
| 8 | Claude API (Sonnet) | 0.141 | 66.6% |
| 12 | V11: V8 + ML Blend | 0.148 | 66.4% |
| **15** | **V18: Adaptive Blend + Variance Scaling** | **0.166** | **65.6%** |

## Approach
1. **Parsed 233 persona JSONs** into structured text profiles and Q&A pairs
2. **Generated spaCy embeddings** (300-dim per persona) for similarity matching
3. Iterated through multiple prediction strategies:
   - Rule-based heuristics using personality scores and demographics
   - Fine-tuned LLaMA-3-8B with Unsloth
   - Claude API (Sonnet) with full persona context
   - ML composites from PCA + survey features
   - **Final: Adaptive ensemble blending Claude + ML predictions**

## Stack
- Python, pandas, numpy, scikit-learn
- spaCy `en_core_web_md`
- Unsloth + LLaMA-3-8B (LoRA fine-tuning)
- Claude Sonnet API
- LightGBM, XGBoost, RandomForest

---

Want me to adjust the tone, add or remove anything?
