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

