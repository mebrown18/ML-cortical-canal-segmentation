# ML-cortical-canal-segmentation
Machine learning segmentation of primary, Haversian, and Volkmann canals in Gorilla gorilla and Pongo pygmaeus cortical bone using synthetic XCT training data

This project was created by McKenzie E. Brown between 2023 and 2027 for a doctoral thesis in the Anthroengineering Lab at King's College London. The parameterized synthetic data generation script was created from scratch with the help of Google's Gemini [1] and Anthropic's Claude [2]. The script produces synthetic 16-bit X-ray computed tomography scans that resemble cropped volumes of interest (VOIs) from _Gorilla gorilla_ and _Pongo pygmaeus_ cortical bone that contain primary, Haversian, and Volkmann canals (PHVCs). This synthetic data was then used to train a random forest (RF) model using the Trainable Weka Segmentation 3D plugin in Fiji [3] and a Swin U-Net Transformer (UNETR) model [4] from Monai [5].

The repository contains the following files:

1. Parameterized R script -  Synthetic_PHVCs.R

This is used to generate synthetic XCT scans of cortical bone VOIs. Each scan requires its own seed number, so to generate 20 scans, 20 seed numbers must be listed. For each scan, a synthetic XCT VOI and the associated binary label field is produced. They are saved once into a "Fiji" folder in tiff format, and once into a "Unet" folder in NIfTI format. 

2. Data augmentation script - XCT_artefact.py

This is used to create artificial beam hardening artefact, ring artefact, or both in user-specified synthetic XCT scans.

3. Batch RF sampling macro - batch_sampling_macro.ijm

This is used to automate the process of sampling pixel classes from all 81 synthetic XCT scans. It produces a *.arff data file which needs to be loaded into the TWS3D GUI to train the model.

4. RF classfier - RF_PHVC_model.model

This is resultant classifier that was trained using data collected by the batch sampling macro. 

5. Swin UNETR model - Swin_UNETR_PHVC_model.pth

These are the model weights from training the Swin UNETR model from scratch on the same 81 synthetic XCT scans. 

References: 
[1] Google. (2025). [Gemini [Language Learning Model]]. Available: https://gemini.google.com
[2] Anthropic. (2026). [Claude (Language Learning Model]]. Available: https://claude.ai
[3] I. Arganda-Carreras et al., “Trainable Weka Segmentation: a machine learning tool for microscopy pixel classification,” Bioinformatics, vol. 33, no. 15, pp. 2424–2426, Aug. 2017, doi: 10.1093/bioinformatics/btx180.
[4] A. Hatamizadeh, V. Nath, Y. Tang, D. Yang, H. R. Roth, and D. Xu, “Swin UNETR: Swin Transformers for Semantic Segmentation of Brain Tumors in MRI Images,” in Brainlesion: Glioma, Multiple Sclerosis, Stroke and Traumatic Brain Injuries, vol. 12962, A. Crimi and S. Bakas, Eds., in Lecture Notes in Computer Science, vol. 12962. , Cham: Springer International Publishing, 2022, pp. 272–284. doi: 10.1007/978-3-031-08999-2_22.
[5] M. J. Cardoso et al., “MONAI: An open-source framework for deep learning in healthcare,” 2022, arXiv. doi: 10.48550/ARXIV.2211.02701.
