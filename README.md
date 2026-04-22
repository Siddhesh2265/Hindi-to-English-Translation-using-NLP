Hindi-to-English Machine
Translation
Transformer-Based Neural Machine Translation (NMT)
Project Overview
This project implements a sequence-to-sequence (Seq2Seq) Transformer model for
translating text from Hindi to English. It leverages a 6-layer Encoder-Decoder
architecture based on BERT, utilizing the cfilt/iitb-english-hindi dataset. 
Architecture Details
Model Type: Encoder-Decoder Transformer
Encoder: 6-Layer BERT (Hidden size: 512, Attention heads: 8)
Decoder: 6-Layer BERT with Cross-Attention (Hidden size: 512, Attention heads: 8)
Tokenizer: Multilingual WordPiece (indic-sentence-bert-nli)
Parameters: Optimized for T4 GPU execution.
Requirements
pip install transformers datasets evaluate accelerate rouge_score
pip install torch torchvision torchaudio
• 
• 
• 
• 
• 
Dataset Cleaning & Preprocessing
To ensure high translation quality, the following steps were implemented:
Lowercasing and punctuation removal.
Filtering out sentences shorter than 3 words to reduce noise.
Byte-Pair Encoding (BPE) or WordPiece tokenization to handle the OOV (Out-of
Vocabulary) problem.
Training Configuration
Hyperparameters:
• Learning Rate: 5e-5
• Batch Size: 16
• Epochs: 3 (with Early Stopping)
• Optimizer: AdamW with Weight Decay (0.01)
• Precision: FP16 (Mixed Precision) 
Key Technical Fixes
This implementation includes specific fixes for common NMT issues:
CUDA Assert Fix: Replaces -100 labels with pad_token_id during metric
computation to prevent out-of-bounds errors on the GPU.
Strategy Alignment: Synchronizes eval_strategy and save_strategy to allow for 
load_best_model_at_end.
Efficient Inference: Uses Beam Search (width=4) to improve translation fluency.
How to Run
Open the notebook in Google Colab.
Switch runtime to T4 GPU.
• 
• 
• 
• 
• 
• 
1. 
2. 
3. 
Run all cells to load data, initialize the model, and begin training.
4. 
Use the 
translate_hindi("your text here") function for testing.
