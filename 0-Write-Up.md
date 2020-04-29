# Title

Team: JHU-CLSP 

- Marie-Philippe Gill
- Nanxin Chen
- Saurabhchand Bhati
- Sonal Joshi 
- Laureano Moro-Velazquez


Affiliations

# Summary Sentence
```
(suggested limit 30 words)

Include 1 short sentence description of your method that can be used in a main text table.
```

We used `tsfresh` to extract timeseries characteristics followed by xgboost with hyperparameter search to predict the on/off status, and the severity of tremor & dyskinesia.  

# Background/Introduction

```
(suggested limit 200 words)

Please try to address the following points:

- What is the motivation for your approach?
  This will include any previous work and observations that you have made about the data
  to suggest your approach is a good one. Provide the reader with an intuition of how you
  approached the problem
- What is the underlying methodology used (e.g., SVM or regression)?
- Where there any novel approaches taken in regards to feature selection, data imputation, ranking, etc?
```

tsfresh + xgboost 

inactivity removal because straight lines 

SVR - regression 
SVR - per patient motivation is MSE fluctuates a lot per patient 

# Methods

```
(suggested limit 800 words)

The methods should cover a full description of your methods so a reader can reproduce them.
Please cover how you processed the data, if any data was imputed or manipulated in any way
(e.g., you mapped data onto pathways or combined different datasets), the underlying algorithm,
any modifications to the underlying method of importance, the incorporation of outside data, and
the approach to predict submitted data.

If you submitted multiple predictions, please specify which is the difference among them
(e.g. only parameters tuning or different algorithms). If needed, you can decide to write one
sub-paragraph for each submission.
```

🔴TODO: What about REAL-PD in the submissions? 

<table>
  <tr>
    <th>Submission</th>
    <th><span style="font-weight:bold">Subchallenge</span></th>
    <th><span style="font-weight:bold">Scheme</span></th>
    <th><span style="font-weight:bold">Fusion</span></th>
  </tr>
  <tr>
    <td rowspan="3">1</td>
    <td>ON/OFF</td>
    <td>tsfresh</td>
    <td></td>
  </tr>
  <tr>
    <td>Tremor</td>
    <td>tsfresh</td>
    <td></td>
  </tr>
  <tr>
    <td>Dyskinesia</td>
    <td>tsfresh</td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="3">2</td>
    <td>ON/OFF</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with global normalization</span></td>
    <td></td>
  </tr>
  <tr>
    <td>Tremor</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with global normalization + SVR</span></td>
    <td><span style="font-weight:400;font-style:normal">Gradient Boosting Regression</span></td>
  </tr>
  <tr>
    <td>Dyskinesia</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with global normalization + SVR</span></td>
    <td><span style="font-weight:400;font-style:normal">Gradient Boosting Regression</span></td>
  </tr>
  <tr>
    <td rowspan="3">3</td>
    <td>ON/OFF</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with hyperparameter search</span></td>
    <td></td>
  </tr>
  <tr>
    <td>Tremor</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with hyperparameter search</span></td>
    <td></td>
  </tr>
  <tr>
    <td>Dyskinesia</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with hyperparameter search</span></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="3">4</td>
    <td>ON/OFF</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with per-patient tunning and using training data for stop criterion</span></td>
    <td></td>
  </tr>
  <tr>
    <td>Tremor</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with per-patient tunning and using training data for stop criterion</span></td>
    <td></td>
  </tr>
  <tr>
    <td>Dyskinesia</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with per-patient tunning and using training data for stop criterion</span><br><span style="font-weight:400;font-style:normal"> + i-vectors with SVR per-patient tunning</span></td>
    <td><span style="font-weight:400;font-style:normal">average of predictions</span></td>
  </tr>
</table>





<table>
  <tr>
    <th>Submission</th>
    <th><span style="font-weight:bold">Subchallenge</span></th>
    <th><span style="font-weight:bold">Scheme</span></th>
    <th><span style="font-weight:bold">Fusion</span></th>
    <th>Final Score<br>on Test Folds</th>
    <th>Ranking</th>
  </tr>
  <tr>
    <td rowspan="3">1</td>
    <td>ON/OFF</td>
    <td>tsfresh</td>
    <td></td>
    <td></td>
    <td>6/15</td>
  </tr>
  <tr>
    <td>Tremor</td>
    <td>tsfresh</td>
    <td></td>
    <td></td>
    <td>9/25</td>
  </tr>
  <tr>
    <td>Dyskinesia</td>
    <td>tsfresh</td>
    <td></td>
    <td></td>
    <td>8/13</td>
  </tr>
  <tr>
    <td rowspan="3">2</td>
    <td>ON/OFF</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with global normalization</span></td>
    <td></td>
    <td></td>
    <td>3/27</td>
  </tr>
  <tr>
    <td>Tremor</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with global normalization + SVR</span></td>
    <td><span style="font-weight:400;font-style:normal">Gradient Boosting Regression</span></td>
    <td></td>
    <td>9/25</td>
  </tr>
  <tr>
    <td>Dyskinesia</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with global normalization + SVR</span></td>
    <td><span style="font-weight:400;font-style:normal">Gradient Boosting Regression</span></td>
    <td></td>
    <td>8/25</td>
  </tr>
  <tr>
    <td rowspan="3">3</td>
    <td>ON/OFF</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with hyperparameter search</span></td>
    <td></td>
    <td></td>
    <td>4/29</td>
  </tr>
  <tr>
    <td>Tremor</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with hyperparameter search</span></td>
    <td></td>
    <td></td>
    <td>2/27</td>
  </tr>
  <tr>
    <td>Dyskinesia</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with hyperparameter search</span></td>
    <td></td>
    <td></td>
    <td>3/27</td>
  </tr>
  <tr>
    <td rowspan="3">4</td>
    <td>ON/OFF</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with per-patient tunning and using training data for stop criterion</span></td>
    <td></td>
    <td></td>
    <td>4/34</td>
  </tr>
  <tr>
    <td>Tremor</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with per-patient tunning and using training data for stop criterion</span></td>
    <td></td>
    <td></td>
    <td>5/33</td>
  </tr>
  <tr>
    <td>Dyskinesia</td>
    <td><span style="font-weight:400;font-style:normal">tsfresh with per-patient tunning and using training data for stop criterion</span><br><span style="font-weight:400;font-style:normal"> + i-vectors with SVR per-patient tunning</span></td>
    <td><span style="font-weight:400;font-style:normal">average of predictions</span></td>
    <td></td>
    <td>3/32</td>
  </tr>
</table>



### Submission 1 

`ON/OFF:` tsfresh 

`Tremor:` tsfresh

`Dyskinesia:` tsfresh

Manually tuning the hyperparameters one by one.

REAL-PD : USed hyperparameters from CIS-PD.

### Submission 2  

`ON/OFF:` tsfresh with global normalization

`Tremor:` tsfresh with global normalization & SVR, using Gradient Boosting Regression for fusion

`Dyskinesia:` tsfresh with global normalization & SVR, using Gradient Boosting Regression for fusion

Manually tuning the hyperparameters one by one.

🟡TODO: What is global normalization? 

🟡TODO: What is gradient boosting regression for fusion? any parameters? 

For the first two submissions, we found the best hyperparameters with CIS-PD database and we used the same ones for REAL-PD. 

REAL-PD : We used the same hyperparameters as CIS-PD again. Did not do global normalization like we did on CIS-PD. 

### Submission 3 - April 8th

`ON/OFF:` tsfresh with hyperparameter search

`Tremor:` tsfresh with hyperparameter search

`Dyskinesia:` tsfresh with hyperparameter search

Some new features were added: 
- FFT 
- Features extracted from the absolute value were added (motivation was 2017 challenge paper)

REAL-PD : We used the files from submission 2. So if you changed the hyperparameters of REAL-PD with the new hyperparameters from CIS-PD submission 3, the same exact label was obtained for all "utterances" of a subjectid. Weird??? We used the hyperparameters from submission 2 but you still used the features added at this stage.

🟡TODO: Nanxin to send the list of features extracted with the package in a table, identifying the differences between the submissions
 
🟡TODO: Nanxin: What are the hyperparameters? 

🟡TODO: What is the range of hyperparameters we searched? 

### Submission 4 

REAL-PD : We did gridsearch and global normalization. 

[[/images/submission4-pipeline.png|Pipeline for dyskinesia in the 4th submission]]

*Fig ?: Pipeline of the 4th submission for dyskinesia. The ON/OFF and tremor subchallenges only consisted of the lower branch (tsfresh + xgboost) and no fusion was performed.*

`ON/OFF:` tsfresh with per-patient tunning and using training data for stop criterion

`Tremor:` tsfresh with per-patient tunning and using training data for stop criterion

`Dyskinesia:` average of predictions:
- tsfresh with per-patient tunning and using training data for stop criterion
- i-vectors with SVR per-patient tunning

The SVR Per-Patient tuning predictions are made by training one SVR per subject. However, the hyperparameters for the SVR are tuned for each subject individually, so they have different values for the `C` parameter of the SVR and also a different number of components when PCA is performed.

To find which configuration is the best for each subject, we compute the weighted final score(*) over the 5 folds for each subject. Then, we choose the configuration that has the lowest weighted final score as the best configuration. 

Initially, we made some experiments with different kernels and epsilon values, but the best results were obtained with a linear kernel and an epsilon of 0.1, so these values are constant in the results reported in the table. The gamma was also set at auto. 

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

dysk_orig_auto60_400fl, ivec 650, 


<table>
  <tr>
    <th></th>
    <th><span style="font-weight:bold">Submission</span></th>
    <th>Train Final Score</th>
    <th><span style="font-weight:bold">Test Final Score</span></th>
  </tr>
  <tr>
    <td rowspan="4">On/Off</td>
    <td>1</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>2</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>3</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>4</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="4">Tremor</td>
    <td>1</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>2</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>3</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>4</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="4">Dyskinesia</td>
    <td>1</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>2</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>3</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>4</td>
    <td></td>
    <td></td>
  </tr>
</table>

# Conclusion/Discussion

```
(suggested limit 200 words)

This section should include a short summary and any insights gained during the algorithm.
For example, which dataset was most informative? You can include future directions.
You may also add some discussion on the general performance of your methodology (if you wish) and if there were pitfalls, what are they?
```

# References 

1. Christ, M., Braun, N., Neuffer, J., & Kempa-Liehr, A. W. (2018). Time series feature extraction on basis of scalable hypothesis tests (tsfresh–a python package). Neurocomputing, 307, 72-77. 


# Authors Statement

`Please list all author’s contributions`

- Marie-Philippe Gill: Data preparation, SVR experiments, write-up, GitHub 
- Nanxin Chen: tsfresh 
- Saurabhchand Bhati: AutoEncoder, LSTM experiments 
- Sonal Joshi: activity detection
- Laureano Moro-Velazquez: MFCC, ivectors, supervision 