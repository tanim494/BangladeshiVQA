**BangladeshiVQA: Reviewer Package**  
   
    
   
  Everything needed to check the numbers in the paper, without access to the authors' machines.  
   
    
   
  **Contents**  
  
|  |  |  
| - | - |  
|   |    |  
|   |    |  
| **Folder** |  **What it holds** |  
| `predictions/` |  The 25 model prediction CSVs on the 718-item test split, exactly as produced (raw, never edited). One file per model and setting, plus the Bangla-BERT and fine-tuned rows. |  
| `judge_files/` |  The GPT-OSS-120B judge verdicts for each run (per-item `RA_fixed`, `judge_verdict`). |  
| `results/` |  `summary_718.csv` (RA, BERTScore, levels per run), `per_cell_counts_718.csv` (per question type, `correct/total`), `judge_summary_718.csv` (agreement, FP, FN), `table3_main_results.tex`, `table6_per_type_results.tex`, `ocr_easyocr_189.csv` and `ocr_easyocr_test18.csv` (EasyOCR OCR outputs with CER/WER), and the test/val splits. |  
| `notebooks/` |  One notebook per model, taken from the actual Kaggle runs (merged where zero-shot and few-shot ran on different accounts), with cell outputs and execution counts stripped. |  
| `MANIFEST.csv` |  Size and md5 of every prediction and judge file, so a reviewer can verify nothing was altered. |  
  
   
   
   
    
   
    
   
  **Evaluation protocol**  
- **Test split**: 718 items (Level 1 = 324, Level 2 = 328, Level 3 = 66; Existence 206, Counting 118, Attribute 328, Reasoning 48, OCR 18).  
- **Refined Accuracy (RA)**: answers are normalized (Unicode NFC, Bangla/Arabic digits to words, dari and punctuation removed, one trailing classifier stripped) and credited when the normalized tokens are equal or one is a contiguous run of the other. A missing answer counts as wrong (n never shrinks).  
- **BERTScore**: `bert-base-multilingual-cased`, layer 9, no baseline rescaling.  
- **Judge**: GPT-OSS-120B, text only (question, ground truth, prediction; never the image). It validates the scorer, not the models.  
- **Format cleanup**: image tokens and leading `উত্তর:` prefixes are stripped in memory before scoring. The raw files in `predictions/` are unchanged.  
   
  **What changed from the reviewed version**  
   
    
   
  The reviewed paper reported 706 evaluated items from a 7,038-pair release. The public release now has 7,197 pairs and a 718-item test split; every number in `results/` is computed on that split. Two Gemini 2.5 models were retired by the provider and were replaced by their successors (Gemini 3.8 Flash and Gemini 3.5 Flash Lite), and Gemini 3.5 Flash by Gemini 3.6 Flash.  
   
  **Notebooks**  
   
  `notebooks/` holds one notebook per model, 12 in all: `qwen-2-5`, `pangea-7b`, `internvl-2-5-8b`, `llama-3-2-vision-11b`, `closed-source`, `smolvlm2-base`, `smolvlm2-finetune`, `banglabert-vit`, `banglabert-resnet50`, `easyocr` (OCR baselines), `scoring-and-tables` (RA-fixed, BERTScore, majority baseline), and `llm-judge`.  
- Where zero-shot and few-shot ran on different Kaggle accounts, the two runs are merged into that model's single notebook.  
- Reruns supersede earlier copies: the later run of a model is the one kept.  
- All cell outputs and execution counts were stripped; the files are source only.  
- Every notebook reads its keys from Kaggle Secrets (`HF_TOKEN`, and `OPENROUTER_API_KEY`); no key is stored in any file here.  
