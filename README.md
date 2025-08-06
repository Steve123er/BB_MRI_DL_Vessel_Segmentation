# BB_MRI_DL_Vessel_Segmentation
basic instructions for inference 
1.) Make sure to follow the nnUNetv_1 instruction and to install it on your system 
2.) Get the trained models from the google drive links for both the attentionU-Net model and for the nnUNet model.  
3.) This has been tested with pytorch 1.11 and with the MONAI framework, the MONAI framework is used for the attention U-Net
2.)Here is how you should predict test cases. Run in sequential order and replace all input and output folder names with your personalized ones
nnUNet_predict -i FOLDER_WITH_TEST_CASES -o OUTPUT_FOLDER_MODEL1 -tr nnUNetTrainerV2 -ctr nnUNetTrainerV2CascadeFullRes -m 3d_fullres -p nnUNetPlansv2.1 -t Task520_AVCID_Take_2
3.) 
