# Predicting Parkinson's medication status, and severity of tremor and dyskinesia from wearable devices using tsfresh, xgboost and SVRs

Team: JHU-CLSP 

- Marie-Philippe Gill <sup>1<sup>*</sup>,2</sup>
- Nanxin Chen <sup>1</sup>
- Saurabhchand Bhati <sup>1</sup>
- Sonal Joshi <sup>1</sup>
- Laureano Moro-Velazquez <sup>1</sup>

<sup>1</sup> Johns Hopkins University
<sup>2</sup> ÉTS Montreal 
<sup>*</sup> Work done as visiting student at Johns Hopkins University

# Summary Sentence

In this project we propose several feature extraction and machine learning techniques to predict self-assessed on/off, tremor, and dyskinesia states within the BeatPD challenge.  For on/off  and tremor sub-challenges, we used `tsfresh` [1] to extract time-series features followed by xgboost with hyperparameter search. For dyskinesia sub-challenge, we fused results obtained using `tsfresh + xgboost` and `Autoencoder+i-vector+Support Vector Regression`.

# Code availability
All the code developed in this challenge is available in this [GitHub repository](https://github.com/Mymoza/BeatPD-CLSP-JHU)

# Background/Introduction

For the duration of the challenge, we were exploring in parallel three approaches: using the tsfresh package to extract features and giving those features to an xgboost classifier, a second approach is using autoencoder features and i-vector embeddings to characterize the time series and Support Vector Regressor (SVR) to predict the final scores, and the third approach is a fusion. 

![All approaches](https://github.com/Mymoza/BeatPD-CLSP-JHU/blob/master/images/all_approaches.png)

*Figure 0: All approaches.*

#### Approach 1 - tsfresh-xgboost:

`tsfresh` [1] was used before in similar challenges [2]. It extracts statistical data from the signal and it has been successfully applied on similar tasks. We choose `xgboost` because it handles well the tabular data coming from `tsfresh` data extraction. Also, decision trees can select important features and combine them to make strong predictions.

#### Approach 2 - Autoencoder-ivectors-SVR:

The problem with using Deep Neural Network-based classifier techniques directly on signals from wearable devices is that there is only one label for a 20-minute file. So, the first step is to reduce the raw signal to features. We used a DNN based auto-encoder (AE) to extract features. Autoencoder as a neural network-based feature extraction method achieves that is proven to be successful in generating abstract features of high dimensional data. Please note that the AE doesn’t use labels and maps serve to extract features. As the files are long enough, we can train the autoencoder. Later we use a representational learning method called i-vector to convert the features into a vector of fixed size, regardless of the length of the signal. In this way, we used a combination of trained AE and i-vector extractor to obtain a single (fixed-sized) vector per signal. We use PCA on the extracted i-vectors features. 

Principal Component Analysis (PCA) is a technique used for dimensionality-reduction of data. The idea is to transform feature dimensions that are correlated with each other to a new set of dimensions (are called principal components which are eigenvectors of the covariance matrix) that are orthogonal to each other. The new dimensions are arranged in descending order of variation retention, so the first principal component contains the most variance, hence the most information. i-vectors after PCA are used as features for Support Vector Regression (SVR) with linear kernel to predict the labels.

Two different SVRs were used: `SVR` was used in the second submission, and `SVR Per Patient` was used in the 4th submission.

#### Approach 3 - Fusion:

A fusion of the predictions from Approach I and Approach II was done using either: 
- Gradient boosting regression. The regressor was trained with the predicted labels from the testing folds from cross-validations.
- Average of predictions

Due to a lack of development dataset, for both approaches, we performed 5-fold cross-validation and we analyzed results of each dataset (CIS-PD and Real-PD) separately.

# Methods

## Data Pre-processing  

[[https://github.com/Mymoza/BeatPD-CLSP-JHU/blob/master/images/data-preprocessing-diagram.png|Different data pre-processing options]]

*Figure 1: Different data pre-processing options.*

After observing plots of the different signals, we could observe that some measurements had very straight lines that looked like the subject had to remove their watch as they were completely still. Also, in some cases, the signal had different offsets. Therefore, we tried to normalize <!-- _{🔶normalize or pre-process?}_ --> the signals by removing inactivity segments and offset.

[[https://github.com/Mymoza/BeatPD-CLSP-JHU/blob/master/images/how-create-masks.png]]

*Figure 2: Steps and parameters to create inactivity masks that allow inactivity removal.*


The offset was removed using a high pass filter. Then, we identified and removed inactivity by creating masks. These steps are explained in figure 2. For a segment to be identified as inactivity, two conditions needed to be met:  

- **Condition 1:**`energy_of_measurement < energy_threshold`: <br> `energy_threshold` is the value of energy above which the frame is considered to have activity. It is a percentage of the maximum energy level recorded in the measurement. For example, if `energy_threshold = 10`, then the threshold for each axis of the accelerometer will be 10% of that max value. Candidates to inactivity removal become every value that's lower than that threshold.  

- **Condition 2:** `duration_of_inactivity > duration_threshold`: <br> `duration_threshold`is the minimum number of consecutive candidates to be removed before the candidates will be indeed removed and confirmed as inactivity. For example, we could decide to only remove sections that are at least 1 minute long of inactivity detected. If it's lower, we don't consider it as inactivity as it's not long enough and we keep the values. 

In the cross-validation experiments, we analyzed the use of original data, offset removal (high pass filtering), and inactivity removal.

For approach 1 (tsfresh and xgboost), the data used was always the original one where inactivity was not removed. Some experiments were made when inactivity was removed, but they didn't provide better results. However, we didn't perform a gridsearch on the inactivity removed data, so maybe that could provide some improvements. 

For the second approach (autoencoder-i-vectors-SVR), the best results were obtained on original data and inactivity removed for ON/OFF and tremor, but dyskinesia was obtaining better results with just original data where inactivity was not removed. 

## Cross-validation with 5-folds 

We empirically decided to do a 5-fold cross-validation per patient. All the measurements of a subject were divided into 5 groups, where we tried to make the groups as balanced as possible, using only on/off as the unique label to balance the groups. In CIS-PD, the subject `1046` did not have any labels for on/off, so tremor labels were used for that subject. 

## Intermediate submissions 

<table>
  <tr>
    <th>Submission</th>
    <th><span style="font-weight:bold">Subchallenge</span></th>
    <th><span style="font-weight:bold">Scheme</span></th>
    <th><span style="font-weight:bold">Fusion</span></th>
    <th>Ranking</th>
  </tr>
  <tr>
    <td rowspan="3">1</td>
    <td>ON/OFF</td>
    <td>tsfresh</td>
    <td></td>
    <td>6/15</td>
  </tr>
  <tr>
    <td>Tremor</td>
    <td>tsfresh</td>
    <td></td>
    <td>9/25</td>
  </tr>
  <tr>
    <td>Dyskinesia</td>
    <td>tsfresh</td>
    <td></td>
    <td>8/13</td>
  </tr>
  <tr>
    <td rowspan="3">2</td>
    <td>ON/OFF</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with global normalization</span></td>
    <td></td>
    <td>3/27</td>
  </tr>
  <tr>
    <td>Tremor</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with global normalization + SVR</span></td>
    <td><span style="font-weight:400;font-style:normal">Gradient Boosting Regression</span></td>
    <td>9/25</td>
  </tr>
  <tr>
    <td>Dyskinesia</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with global normalization + SVR</span></td>
    <td><span style="font-weight:400;font-style:normal">Gradient Boosting Regression</span></td>
    <td>8/25</td>
  </tr>
  <tr>
    <td rowspan="3">3</td>
    <td>ON/OFF</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with hyperparameter search</span></td>
    <td></td>
    <td>4/29</td>
  </tr>
  <tr>
    <td>Tremor</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with hyperparameter search</span></td>
    <td></td>
    <td>2/27</td>
  </tr>
  <tr>
    <td>Dyskinesia</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with hyperparameter search</span></td>
    <td></td>
    <td>3/27</td>
  </tr>
  <tr>
    <td rowspan="3">4</td>
    <td>ON/OFF</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with per-patient tunning and using training data for stop criterion</span></td>
    <td></td>
    <td>4/34</td>
  </tr>
  <tr>
    <td>Tremor</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with per-patient tunning and using training data for stop criterion</span></td>
    <td></td>
    <td>5/33</td>
  </tr>
  <tr>
    <td>Dyskinesia</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with per-patient tunning and using training data for stop criterion</span><br><span style="font-weight:400;font-style:normal"> + i-vectors with SVR per-patient tunning</span></td>
    <td><span style="font-weight:400;font-style:normal">average of predictions</span></td>
    <td>3/32</td>
  </tr>
</table>

*Table 1: Summary of all the experiments for the 4 intermediate rounds of submission.* 


| Submission  | Series | Features
| ------------- | ------------- |  ---------- |
| 1  | x, y, z  | numpy(mean,max,min,std,var,ptp,percentile(10,20,30,40,50,60,70,80,90)), <br>scipy(skew,kurtosis,kstat(1,2,3,4), <br>moment(1,2,3,4),<br>tsfresh
| 2  | x, y, z  | 
| 3  | x, y, z, abs(delta_x), abs(delta_y), abs(delta_z)| +tsfresh(fft(4-34))
| 4  | x, y, z, abs(delta_x), abs(delta_y), abs(delta_z)|

*Table 2: Features used for CIS-PD for the different submissions*

<!-- 
🔴TODO: Laureano commented When we talk about tsfresh, we don’t specify how many features we are using. At some point we say that we added FFT and “Features extracted from the absolute value”. I thought we were already using most of tsfresh features. This text should be a “recipe” so if anyone wants to replicate our experiments, they can do it. 

🔴 Nanxin, what's the difference between tsfresh at submission 1 and +tsfresh(fft(4-34)) ? Is it because previously we were using all features except those ones? 
-->
### Submission 1 

For the first submission, `tsfresh` was used to submit the predictions for all the subchallenges. The hyperparameters were tuned manually. The best hyperparameters chosen for that submission are shown in table 3. 

For the REAL-PD database, the hyperparameters used are the ones we found that worked best on CIS-PD.

For this REAL-PD database, we train three models with the data that we have (for tsfresh): one for watch_accelerometer, other for watch_gyroscope, and one for phone_accelerometer. As some measurements on REAL-PD have watch_acceleromer + watch_gyroscope only, we predict the labels with these two signals and average the prediction. When we have three signals, we measure the distance between all three predictions and discard the one that is farther from the other two. We predict using the average of those two remainings.


| Hyperparameters  	| Values           	|
|------------------	|------------------	|
| objective        	| reg:squarederror 	|
| max_depth        	| 3                	|
| learning_rate    	| 0.05             	|
| subsample        	| 0.8              	|
| colsample_bytree 	| 0.9              	|
| min_child_weight 	| 1                	|
| nthread          	| 12               	|
| random_state     	| 42               	|

*Table 3: Manual hyperparameters chosen for submission 1 & 2.*

### Submission 2  

For the second submission, we performed a label normalization for all subchallenges: we removed the mean label per participant in the training data. That mean was added, afterward, to the prediction in the evaluation.

The pipeline for on/off is shown in Figure 3. For tremor and dyskinesia, a fusion of the predictions from Approach 1 (tsfresh + xgboost) and Approach 2 (autoencoder-ivectors-SVR) were made using gradient boosting regression. The regressor was trained with the predicted labels from the testing folds from cross-validations. Figure 4 and 5 respectively show the pipeline for tremor and dyskinesia. 

The parameters used are the same as for the first submission, and they are shown in table 3.

[[https://github.com/Mymoza/BeatPD-CLSP-JHU/blob/master/images/sub2-onoff-pipeline.png|Pipeline for on/off in the 2nd submission]]

*Figure 3: Pipeline for on/off in the 2nd submission*

[[https://github.com/Mymoza/BeatPD-CLSP-JHU/blob/master/images/sub2-tremor-pipeline-2.png|Pipeline for tremor in the 2nd submission ]]

*Figure 4: Pipeline for tremor in the 2nd submission*

[[https://github.com/Mymoza/BeatPD-CLSP-JHU/blob/master/images/sub2-dysk-pipeline-2.png|Pipeline for dyskinesia in the 2nd submission]]

*Figure 5: Pipeline for dyskinesia in the 2nd submission*

For the first two submissions, we found the best hyperparameters with CIS-PD database and we used the same ones for REAL-PD. 

For the REAL-PD database, we used the same hyperparameters. However, global normalization was nor performed like it was the case for CIS-PD in this second submission. 

### Submission 3

For the third submission, tsfresh with a deeper hyperparameter search was submitted for all subchallenges. At this time, the improvements obtained with the hyperparameter search in Approach 1 in cross-validation were much better than the results obtained Approach 2. 

Some new features were added to the tsfresh features: 
- Fast Fourier Transform (FFT) 
- Features extracted from the absolute value were added (inspired by [2] and [3])


For the REAL-PD database, the same predictions as submission 2 were used. One pitfall we encountered at this stage is that if we used the best set of hyperparameters found on the CIS-PD database, the exact same label was obtained for all the measurement ids of a subject, so that forced us to reuse the hyperparameters from submission 1 and 2. However, the new features were added.

<table>
  <tr>
    <th colspan="2"><span style="font-weight:400;font-style:normal">Hyperparameters</span></th>
    <th>Values</th>
  </tr>
  <tr>
    <td colspan="2">objective</td>
    <td><b>reg:squarederror</b></td>
  </tr>
  <tr>
    <td colspan="2">silent</td>
    <td><b>False</b></td>
  </tr>
  <tr>
    <td colspan="2">max_depth</td>
    <td><b>2</b>, 3, 4, 5, 6</td>
  </tr>
  <tr>
    <td colspan="2">learning_rate</td>
    <td>0.001, 0.01, 0.05, 0.1, 0.2, <b>0.3</b></td>
  </tr>
  <tr>
    <td colspan="2">subsample</td>
    <td>0.5, 0.6, 0.7, 0.8, 0.9, <b>1.0</b></td>
  </tr>
  <tr>
    <td colspan="2">colsample_bytree</td>
    <td>0.4, 0.5, 0.6, 0.7, <b>0.8</b>, 0.9, 1.0</td>
  </tr>
  <tr>
    <td colspan="2">colsample_bylevel</td>
    <td>0.4, <b>0.5</b>, 0.6, 0.7, 0.8, 0.9, 1.0</td>
  </tr>
  <tr>
    <td colspan="2">min_child_weight</td>
    <td><b>0.5</b>, 1.0, 3.0, 5.0, 7.0, 10.0</td>
  </tr>
  <tr>
    <td colspan="2">gamma</td>
    <td>0, 0.25, 0.5, <b>1.0</b></td>
  </tr>
  <tr>
    <td colspan="2">reg_lambda</td>
    <td>0.1, 1.0, 5.0, 10.0, 50.0, <b>100.0</b></td>
  </tr>
  <tr>
    <td colspan="2">n_estimators</td>
    <td>50, <b>100</b>, 500, 1000</td>
  </tr>
</table>

*Table 4: Gridsearch performed for the hyperparameters of the xgboost for the third submission. The values in bold are the ones that provided the best results on the CIS-PD database.* 

### Submission 4 

[[https://github.com/Mymoza/BeatPD-CLSP-JHU/blob/master/images/sub4-onoff-tremor-pipeline.png|Pipeline for ON/OFF and tremor in the 4th submission]]

*Figure 6: Pipeline of the 4th submission for ON/OFF and tremor.*

`ON/OFF:` tsfresh+xgboost with per-patient tunning and using training data for stop criterion

`Tremor:` tsfresh+xgboost with per-patient tunning and using training data for stop criterion

`Dyskinesia:` average of predictions:
- tsfresh with per-patient tunning and using training data for stop criterion
- i-vectors with SVR per-patient tunning

Note: The difference between `tsfresh` and `tsfresh with per-patient tuning` is that the latter uses different hyperparameters for each subject. Those hyperparameters come from the grid search based on our k-fold split for each subject. 

[[https://github.com/Mymoza/BeatPD-CLSP-JHU/blob/master/images/sub4-dysk-pipeline-2.png|Pipeline for dyskinesia in the 4th submission]]

*Fig 7: Pipeline of the 4th submission for dyskinesia.*

The i-vector used for this 4th submission i-vector extractor was trained on original data and was of dimension 650. The autoencoder was with 60 features and a frame length of 400. We experimented with different values as shown in table 5, but these provided the best results.
<!--
🔴 QUESTION: Not sure if "Hyperparameters is a good word as I'm also talking about data?" 
Sonal changed it to Parameter
-->
<table>
  <tr>
    <th></th>
    <th colspan="2"><span style="font-weight:400;font-style:normal">Parameter</span></th>
    <th>Values</th>
  </tr>
  <tr>
    <td>Input</td>
    <td colspan="2">Data Pre-processing</td>
    <td>Original training data, original training data + inactivity removed<br></td>
  </tr>
  <tr>
    <td>i-vector</td>
    <td colspan="2"><span style="font-weight:400;font-style:normal">Dimension</span></td>
    <td>350, 400, 450, 500, 550, 600, 650, 700</td>
  </tr>
  <tr>
    <td rowspan="2">Autoencoder</td>
    <td colspan="2"><span style="font-weight:400;font-style:normal">Nb features</span></td>
    <td>30, 60</td>
  </tr>
  <tr>
    <td colspan="2">Framelength</td>
    <td>240, 320, 400, 480</td>
  </tr>
  <tr>
    <td rowspan="5">SVR</td>
    <td><span style="font-weight:400;font-style:normal">PCA</span></td>
    <td>Nb Components</td>
    <td>350, 400, 450, 500, 550, 600, 650, 700</td>
  </tr>
  <tr>
    <td colspan="2">Kernel</td>
    <td>linear</td>
  </tr>
  <tr>
    <td colspan="2"><span style="font-weight:400;font-style:normal">Epsilon</span></td>
    <td>0.1</td>
  </tr>
  <tr>
    <td colspan="2">C</td>
    <td>2E-13, 2E-11, 2E-9, 2E-7, 2E-5, 2E-3, 2E-1, 2E1 </td>
  </tr>
  <tr>
    <td colspan="2">Gamma</td>
    <td>auto</td>
  </tr>
</table>

*Table 5: Gridsearch performed on the hyperparameters for the i-vector and SVR*

The SVR Per-Patient tuning predictions are made by training one SVR per subject. However, the hyperparameters for the SVR are tuned for each subject individually, so they have different values for the `C` parameter of the SVR and also a different number of components when PCA is performed. 

To find which configuration is the best for each subject, we compute the weighted final score over the 5 folds for each subject. Then, we choose the configuration that has the lowest weighted final score as the best configuration. 

Initially, we made some experiments with different kernels and epsilon values, but the best results were obtained with a linear kernel and an epsilon of 0.1, so these values are constant in the results reported in table 6. The gamma was also set at auto. 

|            	| PCA<br>Nb of components 	| SVR<br>C 	| Weighted Final Score<br>over the 5 folds 	|
|------------	|:-----------------------:	|:--------:	|:----------------------------------------:	|
| 1004     	|          450               	|     0.002     	|     1.1469489658686098                                     	|
| 1007     	|           100              	|     0.002     	|         0.09115239389591206 |
| 1019 	|                 400        	        |       0.2   	|                 0.686931370820251	|
| 1023     	|           300              	|     0.2     	|         0.8462093717280431 |
| 1034     	|           100              	|     20.0     	|         0.7961188257851409 |
| 1038     	|           450              	|     0.002     	|         0.3530848340426855 |
| 1039     	|           450              	|     0.2     	|         0.3826339325882311 |
| 1043     	|           300              	|     0.2     	|         0.5525085362997469 |
| 1044     	|           50              	|     0.002     	|         0.09694768640213237 |
| 1048     	|           650              	|     0.2     	|         0.4505302952804157 |
| 1049     	|           250              	|     0.2     	|         0.4001809543831368 |

*Table 6: Best hyperparameters for each subject found on dysk_orig_auto60* 

For REAL-PD, we performed a gridsearch and applied global normalization. Unlike CIS-PD, there was no per-patient tuning. We tried to tune the best parameters for each task and each subtype (phone_accelerometer, watch_accelerometer, watch_gyroscope), but the best results overall were obtained with tremor and watch_gyroscope. So we used those parameters across the three tasks and subtypes hoping for better generalization.  

| Hyperparameters  	| Values           	|
|------------------	|------------------	|
| objective        	| reg:squarederror 	|
| max_depth        	| 3                	|
| silent        	| False                	|
| learning_rate    	| 0.3             	|
| subsample        	| 0.7              	|
| colsample_bylevel 	| 0.8              	|
| colsample_bytree 	| 0.4              	|
| min_child_weight 	| 5.0                	|
| gamma              	| 1.0               	|
| reg_lambda     	| 50.0               	|
| n_estimators     	| 100               	|

*Table 7: Hyperparameters used for REAL-PD in the 4th submission, for all tasks and all subtasks.*


### Final Submission 

For the final submission, we submitted:
- `ON/OFF`:
    - CIS-PD: 3rd submission + fold average
    - REAL-PD: 3rd submission + fold average
- `Tremor`:
    - CIS-PD: 3rd submission
    - REAL-PD: 3rd submission
- `Dyskinesia`: 
    - CIS-PD: 4th submission
    - REAL-PD: 3rd submission

The 3rd/4th submission means that we used the hyperparameters and method of that submission that we already described previously. There was only a modification for `ON/OFF`, where we used fold average. 

Instead of training one model on the whole training set, we used our 5-fold to get five different models. We averaged predictions from those five models. The benefit of this approach is that for each model, we can use the test fold to do the early stop to avoid overfitting. Also, a combination of five systems may improve the overall performance.

# Conclusion/Discussion

Approach 1 (`tsfresh` and `xgboost`) provided our best results on on/off and tremor subchallenges. Approach 2 (SVR with AutoEncoder features and i-vectors) performed worse than Approach 1 in cross-validation experiments although fusion between Approach 1 and 2 provide the best results for dyskinesia subchallenge. Balancing the folds well with a multilabel dataset proved to be a challenge and have a considerable impact on the results. 


# References 

[1] Christ, M., Braun, N., Neuffer, J. and Kempa-Liehr A.W. (2018). Time Series FeatuRe Extraction on basis of Scalable Hypothesis tests (tsfresh -- A Python package). Neurocomputing 307 (2018) 72-77, doi:10.1016/j.neucom.2018.03.067. [GitHub](https://github.com/blue-yonder/tsfresh)

[2] Wang, J., Song, X., & Farahi, A. Parkinson’s Disease Digital Biomarker DREAM Challenge. [Paper](https://www.biorxiv.org/content/10.1101/2020.01.13.904722v2.full) - [Challenge website](http://dreamchallenges.org/project/parkinsons-disease-digital-biomarker-dream-challenge/) - [Poster](http://midwestbigdatahub.org/wp-content/uploads/2017/09/Parkinson-DREAM-challenge-Poster.pdf).

[3]  Schaff, J. Feature Generation to predict Parkinson’s Bradykinesia, Dyskinesia, and Tremor Symptoms ([syn10611666](https://www.synapse.org/#!Synapse:syn10611666/wiki/493491)) 

# Authors Statement

- Marie-Philippe Gill: Data pre-processing, Approach 2 (autoencoder-ivectors-svr), write-up, GitHub README
- Nanxin Chen: Approach 1 (tsfresh + xgboost)
- Saurabhchand Bhati: AutoEncoder, LSTM experiments 
- Sonal Joshi: Activity detection, Documentation edits 
- Laureano Moro-Velazquez: MFCC, i-vectors, supervision 