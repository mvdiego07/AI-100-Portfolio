# 07 · Generative AI Hands-On: Text Summarization, Text Generation and Image Generation

📓 **[Notebook](generative_ai_models.ipynb)** (run on a Colab GPU)

## Business scenarios and models

| Part | Model | Business task |
|------|-------|---------------|
| A | `google/flan-t5-base` | Summarize Nike's Q1 fiscal 2027 earnings report for a manager |
| B | `openai-community/gpt2` | Draft ad copy for a soccer cleat ("Velocity Pro") |
| C | `stable-diffusion-v1-5` | Generate product photos of the cleat for a website |
| D | — | Evaluation and responsible AI |

## What I did

- **Part A:** I built on the class FLAN-T5 demo: a real earnings report instead of a toy example, a larger model, a more specific prompt, and an automatic check of which of 9 key facts made it into the summary.
- **Part B:** I compared a simple prompt ("Our new soccer cleats are…") with a detailed one (product name, features, target customer).
- **Part C:** I compared a simple image prompt with a detailed one (white background, side view, studio lighting).
- **Part D:** I evaluated all three models and set out the human review each output would need before real business use.

## Findings

- FLAN-T5 kept only **2 of 9 key facts** (revenue and its decline). Small models keep the headline numbers and drop details like margins, cost programs and outlook.
- Detailed prompts improved both GPT-2's ad copy and Stable Diffusion's images a lot. The models only know what the prompt tells them.
- GPT-2 made up product details, which would be false advertising if published. **These outputs are first drafts, not final content.**
