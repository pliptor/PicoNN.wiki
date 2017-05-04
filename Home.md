# Welcome to the PicoNN wiki!

## Notes for SVM reference 

### Linux libsvm package has a convenient and automated way of training PicoNN train vector

```
 svm-easy svm_train.txt svm_test.txt
```

It trains svm using by default the radial basis kernel. 

```
Best c=0.125, g=8.0 CV rate=98.6667
Training...
Output model: svm_train.txt.model
Scaling testing data...
Testing...
Accuracy = 35.05% (3505/10000) (classification)
Output prediction: svm_test.txt.predict
```
In fact, it even generates a prediction file if a test file is provided. The radial basis kernel works 
pretty well for this train file. The accuracy of 35.05% is because the test file contains all-zeros as
label so only about a third of the labels will be correct. The 98.6667 figure is the train file prediction
accuracy.

To just look for the SVM parameters for a linear kernel (-t 0) and cross-validation of 10 folds:
```
svm-grid -v 10 -t 0 svm_train.txt

[local] 13 3 49.3333 (best c=2.0, g=0.0078125, rate=51.0)
[local] 13 -9 49.3333 (best c=2.0, g=0.0078125, rate=51.0)
[local] 13 -3 49.3333 (best c=2.0, g=0.0078125, rate=51.0)
2.0 0.0078125 51.0
```
The linear kernel is not a good fit. Even the train file has only 51% accuracy.

To just look for the SVM parameters for a polynomial (-t 1, 3rd degree) kernel:

```
svm-grid -v 10 -t 1 svm_train.txt

[local] 13 3 69.0 (best c=2048.0, g=2.0, rate=76.0)
[local] 13 -9 50.3333 (best c=2048.0, g=2.0, rate=76.0)
[local] 13 -3 73.6667 (best c=2048.0, g=2.0, rate=76.0)
2048.0 2.0 76.0
```

It is better than the linear kernel but not great.

Finally, let's look for the SVM parameters for a sigmoid kernel:

```
svm-grid -v 10 -t 3 -r -1  svm_train.txt

[local] 13 -9 51.0 (best c=32768.0, g=0.5, rate=96.6667)
[local] 13 -3 89.0 (best c=32768.0, g=0.5, rate=96.6667)
32768.0 0.5 96.6667
```

