# CPCS 405 Group 2

The five notebooks contain the complete project code. Open them in Colab and use the same Google Drive account. All notebooks write to My Drive / CPCS405_Group2_Notebooks.

1. Run 01 Prepare IMDb on CPU, or use the split you already saved with this project.
2. Run 02 Extreme Fine-Tuning on an L4 or another GPU with BF16 support through validation. Keep its runtime connected.
3. Run 03 Logistic Regression on CPU through selecting settings. Keep its runtime connected.
4. Return to 02 for the EFT test cell, then to 03 for the logistic regression test cell.
5. Run 04 RoBERTa Baselines on an L4 or another GPU with BF16 support.
6. Run 05 Results and Error Analysis on CPU.

The saved GPU runs used an NVIDIA L4. The GPU notebooks use batch size 64, BF16, and a 512-token limit. The three run seeds are 42, 43, and 44. The one-, five-, and ten-epoch encoders start independently. I-ELM and logistic regression share the same frozen features. Both settings are chosen using validation before the test cells.

Download the executed notebooks from Colab and place them back in notebooks/ before zipping the whole folder.

The authors' original EFT source is provided in upstream/extreme_fine_tuning.py. Notebook 02 adapts its I-ELM trainer to accept saved features and follows Eq. 5 of the paper. Group 2 added the logistic-regression baseline. [Authors' repository](https://github.com/up-33/extreme-fine-tuning/tree/ff6b155f2ff81ff36115fb39c998454815009cd8) | [Paper](https://aclanthology.org/2024.eacl-short.32/)
