# Create Autoencoder features 

1. `cd /export/b19/mpgill/BeatPD/`
2. `source activate keras_tf2`

The features are extracted using a sliding window approach. A window of size `W` and shift `H` is used for selecting the data points from the smartwatch/smartphone signal. All three axis are selected and the selected data points are reshaped to generate a vector of size 3*W. An auto-encoder is used for dimensionality reduction and for projecting this vector into a much smaller dimension `d`.
An auto-encoder consists of two parts: an encoder that maps the input data into a smaller latent space and a decoder which tries to reconstruct the input from the latent embedding. The goal of the auto-encoder is to reconstruct the input as closely as possible. The auto-encoder is trained with mean squared loss between the input and reconstruction. For the Auto-encoders, residual connection are used. Residual connection allow very deep networks to be trained. 

Unless stated otherwise, the basic parameters are feature size `d` = 30, frame length `W` = 400, frame shift `H` = 200 and cis training database is used. 


## CIS-PD: training features 

To get features on the training subset for CIS-PD, use `python train_AE.py`. 

The arguments you should be aware of: 
- `--latent_dim`: Optional. Default value is 30. We used `30` or `60`. 
- `-dlP`:
    - `my_data_path`: Optional. Absolute path to the data we want to use to extract features. Typically, it would either be `cis-pd.training_data/` or `cis-pd.training_data.high_pass/`. Default value is `cis-pd.training_data/`
    - `my_mask_path`: Absolute path to the mask to use if `remove_inactivity` is True. 
    - `remove_inactivity`: Can be either `True` or `False`
    - `frame_length`: Frame length to use. We used `240`, `320`, `400`, `480`.  
- `--saveAEFeats`: If provided, then the features will be provided in the directory provided with the `--saveFeatDir` flag
- `--saveFeatDir`: Absolute path to where the features should be saved. 

### Examples of commands

`$ python train_AE.py -dlP '{"my_data_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.training_data/", "my_mask_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.training_data.high_pass_mask/", "remove_inactivity":"True","frame_length":240}' --saveAEFeats --saveFeatDir "/export/b19/mpgill/BeatPD/AE_30ft_240fl_orig_inactivity_removed/"`

- `AE_30ft_240fl_orig_inactivity_removed`

`$ NO COMMAND YET`

- `/export/b03/sbhati/PD/BeatPD/AE_feats` : 30 features, 400 frame length, inactivity not removed. Original data. Equivalent to `AE_30ft_orig`

`$ python train_AE.py --saveAEFeats -dlP '{"remove_inactivity": "True", "my_data_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.training_data/", "my_mask_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.training_data.high_pass_mask/"}'`

- `AE_30ft_orig_inactivity_removed/` : 30 features, 400 frame length, inactivity removed from original training data. 400 fl

`$ python train_AE.py --saveAEFeats -dlP '{"remove_inactivity": "True", "frame_length":320, "my_data_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.training_data/", "my_mask_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.training_data.high_pass_mask/"}' --saveFeatDir "/export/b19/mpgill/BeatPD/AE_30ft_320fl_orig_inactivity_removed/"`

- `AE_30ft_320fl_orig_inactivity_removed` : 30 features, inactivity removed from original data with 320 fl 

`$ python train_AE.py --saveAEFeats -dlP '{"remove_inactivity": "True", "my_data_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.training_data.high_pass/", "my_mask_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.training_data.high_pass_mask/"}'`

- `AE_30ft_high_pass_inactivity_removed/` : 30 features, inactivity removed from the high pass filtered training data. 400 fl

`$ python train_AE.py --saveAEFeats -dlP '{"remove_inactivity": "False", "my_data_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.training_data.high_pass/", "my_mask_path": "None"}'`

- `AE_30ft_high_pass/` : 30 features, high pass on training data (inactivity is not removed). 400 fl



`$ python train_AE.py --latent_dim 60 -dlP '{"my_data_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.training_data/", "my_mask_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.training_data.high_pass_mask/", "remove_inactivity":"True","frame_length":240}' --saveAEFeats --saveFeatDir "/export/b19/mpgill/BeatPD/AE_60ft_240fl_orig_inactivity_removed/"`

- `AE_60ft_240fl_orig_inactivity_removed`


`$ python train_AE.py --latent_dim 60 -dlP '{"remove_inactivity":"False","frame_length":480}' --saveAEFeats --saveFeatDir "/export/b19/mpgill/BeatPD/AE_60ft_480fl_orig/"`

- `AE_60ft_480fl_orig` : 60 ft, frame length 480, original data. Inactivity is not removed.

`$ python train_AE.py --latent_dim 60 -dlP '{"my_mask_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.training_data.high_pass_mask/", "remove_inactivity":"True","frame_length":480}' --saveAEFeats --saveFeatDir "/export/b19/mpgill/BeatPD/AE_60ft_480fl_orig_inactivity_removed/"`

- `AE_60ft_480fl_orig_inactivity_removed` : 60 ft, frame length 480, original data. Inactivity is removed. 

`$ python train_AE.py --latent_dim 60 -dlP '{"remove_inactivity":"False"}' --saveAEFeats --saveFeatDir "/export/b19/mpgill/BeatPD/AE_60ft_400fl_orig/"`

- `AE_60ft_400fl_orig` : 60 ft, frame length 400, original data. Inactivity is not removed.  

`$ python train_AE.py --latent_dim 60 -dlP '{"my_mask_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.training_data.high_pass_mask/", "remove_inactivity":"True"}' --saveAEFeats --saveFeatDir "/export/b19/mpgill/BeatPD/AE_60ft_400fl_orig_inactivity_removed/"`

- `AE_60ft_400fl_orig_inactivity_removed` : 60 ft, frame length 400, original data. Inactivity is removed. TODO

`$ python train_AE.py --latent_dim 60 -dlP '{"remove_inactivity":"False","frame_length":320}' --saveAEFeats --saveFeatDir "/export/b19/mpgill/BeatPD/AE_60ft_320fl_orig/"`

- `AE_60ft_320fl_orig` : 60 ft, frame length 320, original data. Inactivity is not removed. 

`$ python train_AE.py --latent_dim 60 -dlP '{"my_mask_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.training_data.high_pass_mask/", "remove_inactivity":"True","frame_length":320}' --saveAEFeats --saveFeatDir "/export/b19/mpgill/BeatPD/AE_60ft_320fl_orig_inactivity_removed/"`

- `AE_60ft_320fl_orig_inactivity_removed` : 60 ft, frame length 320, original data. Inactivity is removed. 



## CIS-PD: Ancillary features 

1. Open `train_AE.py`
2. Uncomment line 71 to 74 to use ancillary data instead of training data 
3. Save and run the following command
4. Don't forget to comment again lines 71 to 74 

`$ python train_AE.py -dlP '{"my_data_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.ancillary_data/", "my_mask_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.ancillary_data.high_pass_mask/", "remove_inactivity": "False"}' --saveAEFeats --saveFeatDir "/export/b19/mpgill/BeatPD/cis_ancillary_AE_30ft_orig/"`

- `cis_ancillary_AE_30ft_orig`

`$ python train_AE.py -dlP '{"my_data_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.ancillary_data/", "my_mask_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.ancillary_data.high_pass_mask/", "remove_inactivity": "True"}' --saveAEFeats --saveFeatDir "/export/b19/mpgill/BeatPD/cis_ancillary_AE_30ft_orig_inactivity_removed/"`

- `cis_ancillary_AE_30ft_orig_inactivity_removed` : 400 fl. 30 fts. Ancillary Data. Inactivity removed 

## CIS-PD: testing features 

`$ python test_AE.py -dlP '{"my_data_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.testing_data/", "my_mask_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.testing_data.high_pass_mask/", "remove_inactivity": "False"}' --saveAEFeats --saveFeatDir "/export/b19/mpgill/BeatPD/cis_testing_AE_30ft_orig/"`

- `cis_testing_AE_30ft_orig`

`$ python test_AE.py -dlP '{"my_data_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.testing_data/", "my_mask_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.testing_data.high_pass_mask/", "remove_inactivity": "True"}' --saveAEFeats`

- `cis_testing_AE_30ft_orig_inactivity_removed`

We won't do the following as they're not obtaining better results : 

`$ python test_AE.py -dlP '{"my_data_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.testing_data.high_pass/", "my_mask_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.testing_data.high_pass_mask/", "remove_inactivity": "True"}'`

- `cis_testing_AE_30ft_high_pass_inactivity_removed`

`$ python test_AE.py -dlP '{"my_data_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.testing_data.high_pass/", "my_mask_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.testing_data.high_pass_mask/", "remove_inactivity": "False"}'`

- `cis_testing_AE_30ft_high_pass`

`$ python test_AE.py --latent_dim 60 -dlP '{"my_data_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.testing_data/", "my_mask_path": "/home/sjoshi/codes/python/BeatPD/data/BeatPD/cis-pd.testing_data.high_pass_mask/", "remove_inactivity": "False"}' --saveAEFeats --saveFeatDir "/export/b19/mpgill/BeatPD/cis_testing_AE_60ft_orig/"`

- `cis_testing_AE_60ft_orig`

## REAL-PD: training features 

`python train_AE_real.py -dlP '{"sw_acc_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data/smartwatch_accelerometer/", "sw_acc_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass_mask/smartwatch_accelerometer/","sw_gyro_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data/smartwatch_gyroscope/","sw_gyro_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass_mask/smartwatch_gyroscope/", "remove_inactivity": "False"}'  --saveAEFeats --saveFeatDir "/export/b19/mpgill/BeatPD/real_train_AE_30ft_orig/"`

- `/export/b19/mpgill/BeatPD/real_train_AE_30ft_orig/` : 30 ft, 400 fl (should be the same content as `/export/b03/sbhati/PD/BeatPD/real_AE_feats`) 

`python train_AE_real.py -dlP '{"sw_acc_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data/smartwatch_accelerometer/", "sw_acc_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass_mask/smartwatch_accelerometer/","sw_gyro_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data/smartwatch_gyroscope/","sw_gyro_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass_mask/smartwatch_gyroscope/", "remove_inactivity": "True"}'  --saveAEFeats`

- `/export/b19/mpgill/BeatPD/real_train_AE_30ft_orig_inactivity_removed/`

`$ python train_AE_real.py -dlP '{"sw_acc_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass/smartwatch_accelerometer/", "sw_acc_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass_mask/smartwatch_accelerometer/","sw_gyro_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass/smartwatch_gyroscope/","sw_gyro_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass_mask/smartwatch_gyroscope/", "remove_inactivity": "True"}'  --saveAEFeats`

- /export/b19/mpgill/BeatPD/real_train_AE_30ft_high_pass_inactivity_removed/

`$ python train_AE_real.py -dlP '{"sw_acc_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass/smartwatch_accelerometer/", "sw_acc_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass_mask/smartwatch_accelerometer/","sw_gyro_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass/smartwatch_gyroscope/","sw_gyro_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass_mask/smartwatch_gyroscope/",  "remove_inactivity": "False"}'  --saveAEFeats`

- `/export/b19/mpgill/BeatPD/real_train_AE_30ft_high_pass/` : 30 features, high pass on training data (inactivity is not removed)

(`sw_acc_data_path`, `sw_acc_mask_path`, `sw_gyro_data_path` and `sw_gyro_mask_path` are not necessary in the following command as these are their default values) 

`$ python train_AE_real.py --latent_dim 60 -dlP '{"sw_acc_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data/smartwatch_accelerometer/", "sw_acc_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass_mask/smartwatch_accelerometer/","sw_gyro_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data/smartwatch_gyroscope/","sw_gyro_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass_mask/smartwatch_gyroscope/", "remove_inactivity": "False", "frame_length":480}'  --saveAEFeats --saveFeatDir "/export/b19/mpgill/BeatPD/real_train_AE_60ft_480fl_orig/"`

- `real_train_AE_60ft_480fl_orig`

`$ python train_AE_real.py --latent_dim 60 -dlP '{"sw_acc_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data/smartwatch_accelerometer/", "sw_acc_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass_mask/smartwatch_accelerometer/","sw_gyro_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data/smartwatch_gyroscope/","sw_gyro_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass_mask/smartwatch_gyroscope/", "remove_inactivity": "True", "frame_length":480}'  --saveAEFeats --saveFeatDir "/export/b19/mpgill/BeatPD/real_train_AE_60ft_480fl_orig_inactivity_removed/"`

- `real_train_AE_60ft_480fl_orig_inactivity_removed` 

`$ python train_AE_real.py --latent_dim 60 -dlP '{"sw_acc_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data/smartwatch_accelerometer/", "sw_acc_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass_mask/smartwatch_accelerometer/","sw_gyro_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data/smartwatch_gyroscope/","sw_gyro_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass_mask/smartwatch_gyroscope/", "remove_inactivity": "False"}'  --saveAEFeats --saveFeatDir "/export/b19/mpgill/BeatPD/real_train_AE_60ft_400fl_orig/"`

- `real_train_AE_60ft_400fl_orig` 

`$ python train_AE_real.py --latent_dim 60 -dlP '{"sw_acc_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data/smartwatch_accelerometer/", "sw_acc_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass_mask/smartwatch_accelerometer/","sw_gyro_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data/smartwatch_gyroscope/","sw_gyro_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass_mask/smartwatch_gyroscope/", "remove_inactivity": "True"}'  --saveAEFeats --saveFeatDir "/export/b19/mpgill/BeatPD/real_train_AE_60ft_400fl_orig_inactivity_removed/"`

- `real_train_AE_60ft_400fl_orig_inactivity_removed` 

`$ python train_AE_real.py --latent_dim 60 -dlP '{"sw_acc_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data/smartwatch_accelerometer/", "sw_acc_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass_mask/smartwatch_accelerometer/","sw_gyro_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data/smartwatch_gyroscope/","sw_gyro_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass_mask/smartwatch_gyroscope/", "remove_inactivity": "False", "frame_length":320}'  --saveAEFeats --saveFeatDir "/export/b19/mpgill/BeatPD/real_train_AE_60ft_320fl_orig/"`

- `real_train_AE_60ft_320fl_orig`  

`$ python train_AE_real.py --latent_dim 60 -dlP '{"sw_acc_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data/smartwatch_accelerometer/", "sw_acc_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass_mask/smartwatch_accelerometer/","sw_gyro_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data/smartwatch_gyroscope/","sw_gyro_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.training_data.high_pass_mask/smartwatch_gyroscope/", "remove_inactivity": "True", "frame_length":320}'  --saveAEFeats --saveFeatDir "/export/b19/mpgill/BeatPD/real_train_AE_60ft_320fl_orig_inactivity_removed/"`

- `real_train_AE_60ft_320fl_orig_inactivity_removed` 

## REAL-PD: Ancillary Features 

1. Edit `train_AE_real.py`
2. Uncomment line 72 and 73 
3. Edit line 141 to add this ancillary mode : `temp_path = get_data_path(data_type,'smartwatch_accelerometer',"ancillary")`
4. Run the following command (from `ml_dl` folder)
5. Don't forget to undo the changes we just did when you're done getting features. 

`$ python train_AE_real.py -dlP '{"sw_acc_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.ancillary_data/smartwatch_accelerometer/", "sw_acc_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.ancillary_data.high_pass_mask/smartwatch_accelerometer/","sw_gyro_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.ancillary_data/smartwatch_gyroscope/","sw_gyro_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.ancillary_data.high_pass_mask/smartwatch_gyroscope/", "remove_inactivity": "False"}'  --saveAEFeats --saveFeatDir "/export/b19/mpgill/BeatPD/real_ancillary_AE_30ft_orig/"`

- `/export/b19/mpgill/BeatPD/real_ancillary_AE_30ft_orig/`

`$ python train_AE_real.py -dlP '{"sw_acc_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.ancillary_data/smartwatch_accelerometer/", "sw_acc_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.ancillary_data.high_pass_mask/smartwatch_accelerometer/","sw_gyro_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.ancillary_data/smartwatch_gyroscope/","sw_gyro_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.ancillary_data.high_pass_mask/smartwatch_gyroscope/", "remove_inactivity": "True"}'  --saveAEFeats --saveFeatDir "/export/b19/mpgill/BeatPD/real_ancillary_AE_30ft_orig_inactivity_removed/"`

- `/export/b19/mpgill/BeatPD/real_ancillary_AE_30ft_orig_inactivity_removed/`

## REAL-PD: testing features 


`$ NO COMMAND`

`/export/b03/sbhati/PD/BeatPD/real_AE_feats_test` : Real Testing Data. Original data. 30 ft. 400 fl ("real_testing_AE_30ft_orig") 

`$ python test_AE_real.py -dlP '{"sw_acc_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.testing_data/smartwatch_accelerometer/", "sw_acc_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.testing_data.high_pass_mask/smartwatch_accelerometer/","sw_gyro_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.testing_data/smartwatch_gyroscope/","sw_gyro_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.testing_data.high_pass_mask/smartwatch_gyroscope/", "remove_inactivity": "True"}'  --saveAEFeats`

- `/export/b19/mpgill/BeatPD/real_testing_AE_30ft_orig_inactivity_removed/`: 400 fl, 30 fts

`$ python test_AE_real.py -dlP '{"sw_acc_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.testing_data.high_pass/smartwatch_accelerometer/", "sw_acc_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.testing_data.high_pass_mask/smartwatch_accelerometer/","sw_gyro_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.testing_data.high_pass/smartwatch_gyroscope/","sw_gyro_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.testing_data.high_pass_mask/smartwatch_gyroscope/", "remove_inactivity": "True"}'  --saveAEFeats`

- `real_testing_AE_30ft_high_pass_inactivity_removed` : 400 fl, 30 fts

`$ python test_AE_real.py -dlP '{"sw_acc_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.testing_data.high_pass/smartwatch_accelerometer/", "sw_acc_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.testing_data.high_pass_mask/smartwatch_accelerometer/","sw_gyro_data_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.testing_data.high_pass/smartwatch_gyroscope/","sw_gyro_mask_path":"/home/sjoshi/codes/python/BeatPD/data/BeatPD/real-pd.testing_data.high_pass_mask/smartwatch_gyroscope/", "remove_inactivity": "False"}'  --saveAEFeats`

- `real_testing_AE_30ft_high_pass` : inactivity is not removed. 400 fl, 30 fts