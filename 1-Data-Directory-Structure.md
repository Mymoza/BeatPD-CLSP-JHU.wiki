This page only gives a reference about what folders can be in the data directory and what they contains.

It was listed thoroughly for CIS-PD database, but you can image that REAL-PD contains all the similar folders as well. 

```
|--cis-pd.ancillary_data : 352 extra files given by the challenge. 
|--cis-pd.ancillary_data.high_pass_mask : Mask with [0,1] of where the high pass filter identified
|                                         inactivity on ancillary data
|
|--cis-pd.clinical_data : Demographics data about the subjects_id and measurement_id 
|   |
|   |------ CIS-PD_Demographics.csv
|   |------ CIS-PD_UPDRS_Part3.csv
|   |------ CIS-PD_UPDRS_Part1_2_4.csv
|  
|--cis-pd.data_labels
|   |
|   |------ CIS-PD_Ancillary_Data_IDs_Labels.csv
|   |------ CIS-PD_Training_Data_IDs_Labels.csv
|
|
|--cis-pd.training_data : 1858 files - Original training data without any edits
|--cis-pd.training_data.wav_X : Wav files of the training data — the inactivity is NOT removed
|--cis-pd.training_data.wav_Y
|--cis-pd.training_data.wav_Z
|
|--cis-pd.training_data.derivative_original_data : first derivative of accelerometer. High pass filter was also 
|                                                   applied so inactivty is removed in these files.  
|
|--cis-pd.training_data.high_pass : Original data where high pass filtered was applied.
|--cis-pd.training_data.high_pass.wav_X : High Pass filtered data to wav files (inactivity is not removed) 
|--cis-pd.training_data.high_pass.wav_Y 
|--cis-pd.training_data.high_pass.wav_Z
|
|--cis-pd.training_data.high_pass_mask : Mask with [0,1] of where the high pass filter identified inactivity 
|--cis-pd.training_data.high_pass_mask.wav_X : Original data where inactivity is removed to wav files 
|--cis-pd.training_data.high_pass_mask.wav_Y 
|--cis-pd.training_data.high_pass_mask.wav_Z
|
|--cis-pd.training_data.k_fold_v1 : Labels divided in 5 folds from which we can read the measurement_id 
|--cis-pd.training_data.k_fold_v2 : Balanced (as much as possible) folds. NaN are replaced with -1 values
|--cis-pd.training_data.k_fold_v3 : Balanced (as much as possible) folds. NaNs are used. 
|
|--cis-pd.testing_data
|--cis-pd.testing_data.high_pass
|--cis-pd.testing_data.high_pass_mask
|
|--real-pd.ancillary_data : Extra data given by the challenge
|--real-pd.ancillary_data.high_pass_mask
|
|--real-pd.clinical_data : Demographics data about the subjects_id and measurement_id 
|--real-pd.data_labels
|   |
|   |------ REAL-PD_Ancillary_Data_IDs_Labels.csv
|   |------ REAL-PD_Training_Data_IDs_Labels.csv
|
|--real-pd.training_data : Original training data without any edits 
|   |
|   |------ smartphone_accelerometer : 526 files
|   |------ smartwatch_accelerometer : 535 files
|   |------ smartwatch_gyroscope : 535 files 
|
```