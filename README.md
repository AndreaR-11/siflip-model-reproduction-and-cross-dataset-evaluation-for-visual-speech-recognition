# SiFLIP Visual Speech Recognition (Speaker-Independent Evaluation)

This project reproduces the **SiFLIP (Speaker-Independent Feature Learning for Visual Speech Recognition)** framework and evaluates its performance through cross-dataset validation on the **EGCLLC** dataset. The implementation focuses on improving speaker-independent lip-reading by learning disentangled visual speech representations that generalize across unseen speakers.

The model integrates a hierarchical deep learning architecture comprising **3D-CNN**, **Bi-GRU**, and a **Transformer Encoder**, along with implicit and explicit feature disentanglement modules. Performance was evaluated using **Character Error Rate (CER)**, **Word Error Rate (WER)**, **Accuracy**, **Macro F1**, and **Weighted F1**, achieving **CER: 0.1999**, **WER: 0.3288**, and **Accuracy: 61.2%**. Additional analysis of facial landmark importance and training behavior was conducted to assess speaker-invariant feature learning and model generalization.

**Tech Stack:** Python, PyTorch, OpenCV, NumPy, Pandas, Google Colab, KenLM, Montreal Forced Aligner (MFA), Git.
