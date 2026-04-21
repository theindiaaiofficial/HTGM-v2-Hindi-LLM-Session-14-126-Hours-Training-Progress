# HTGM v2 Hindi LLM – Session 14 | 126 Hours Training Progress

## Overview

Session 14 of HTGM v2 Hindi LLM training is now completed.

This session focused on stable checkpoint continuation, stronger validation control, and pushing the model beyond the important 32K+ optimizer steps milestone.

After 126+ total training hours, the model is showing better consistency, controlled validation, and stronger long-session reliability.

This repository documents the real progress of building a Hindi LLM from scratch using a GPT-style Transformer architecture.

---

## Session Information

- Session Number: 14
- Total Training Time: 126+ Hours
- Total Sessions Completed: 14
- Major Milestone: 32K+ Optimizer Steps Crossed

---

## Technical Details

- Model Name: HTGM v2
- Type: Hindi Large Language Model (Hindi LLM)
- Architecture: GPT-style Transformer
- Model Size: 163.4M Parameters
- Sequence Length: 2048
- Vocabulary Size: 100,000
- Dataset Size: ~41GB
- Dataset Source: AI4Bharat Sangrah + Manual Cleaning
- Training Platform: Kaggle
- GPU: 2x T4
- Tokenizer: Hugging Face BPE-based Tokenizer

---

## Training Progress

- Total Planned Optimizer Steps: 923,382
- Resumed From Checkpoint Step: 1,022,541
- Current Training Step: 32,635+
- Mid Checkpoint Saved: ckpt_s32000.pt
- Final Checkpoint Saved: ckpt_final_s1044335.pt

---

## Dataset Used

### Loaded Chunks

- chunk_1.txt
- chunk_2.txt
- chunk_3.txt

---

## Training Metrics

### Core Metrics

- Training Loss: 4.5649
- Final Validation Loss: 4.9469
- Final Validation Perplexity (PPL): 140.74
- Training Perplexity: 96.05

### Optimization Metrics

- Learning Rate: 2.04e-05
- Gradient Global Norm: 0.2969
- Tokens Per Second: ~2869

---

## Checkpoint Strategy

Training resumed from a previous checkpoint instead of restarting from scratch.

### Benefits

- Safe long training workflow
- Stable continuation across sessions
- Hyperparameter testing without losing progress
- Reliable optimizer and scheduler recovery

This makes long Hindi LLM experiments practical and efficient.

---

## Observations

### What Improved

- Validation remains stable
- Perplexity stays controlled near 140
- Gradient norm remains stable
- GPU performance stayed strong
- No major crashes
- W&B monitoring active
- Smooth checkpoint saving

### Why It Matters

Crossing 32K+ steps is important, but validation stability matters even more.

This session proves that better optimization is more valuable than simply training longer.

---

## Current Status

- Training is stable
- Validation is strong
- Model learning quality is improving
- Long-session reliability is working

Still not production-ready, but the foundation is becoming much stronger.

---

## Next Steps

- Apply Supervised Fine-Tuning (SFT)
- Improve instruction-following capability
- Better dataset structuring
- Continue longer training sessions
- Improve response quality and coherence

---

## Author

Mahesh Editor  
India AI Official

---

## Build in Public

This project is shared publicly to document real AI development, not just final results.

Every checkpoint, problem, fix, and improvement is part of the journey.
