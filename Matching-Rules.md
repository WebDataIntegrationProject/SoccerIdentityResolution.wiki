## Linear Combination
### Data

* **Training Set**: XML files (e.g. kaggle.xml, transfermarkt.xml)
* **Test Set**: Gold Standard

**Note**: As the XMLs can contain a lot of data, we have to use blocking methods to improve the run time performance. With thousands of example at once in the training set and multiple comparators / models used, the program will run for a very long time. Therefore, a good blocking strategy is important! (see: [Blocking](https://github.com/WebDataIntegrationProject/SoccerIdentityResolution/wiki/Blocking))

### Short Summary

The linear combination is a very simple approach. It computes a comparison score for each comparison based on the following formula:

**score = w1 * comp_A + w2 * comp_B + w3 * comp_C**

*with:* 
* *comp_A,comp_B,comp_C = different comparators* 
* *w1,w2,w3 = weights (must sum up to 1!)*

This means you have to decide **manually** on the following:
* **Comparators**: 
    * Which feature should be compared (e.g. fullName or height)?
    * Which measure should be used to compare the feature (e.g. Levenshtein or cosine similarity)?

* **Weights**:
     * How important is each feature for the overall comparison (e.g. 0.6 for Levenshtein of fullName and 0.4 for cosine on nationality)? 

## Machine Learning
### Data

* **Training Set**: Subset #1 of the Gold Standard
* **Test Set**: Subset #2 of the Gold Standard

**Note**: Subset #1 should not contain any samples of Subset #2!

### Short Summary
Equally to the Linear Comparison, you have to decide on the features (= comparators) in the beginning. See bullet point "Comparators" of the linear comparison section above. Hence, your input for the learning algorithm are comparison values based on different comparators. 

Instead of combining these just linearly, with machine learning you can combine them with more sophisticated models. This means you have to decide which learning algorithm or ensemble learner you want to use (e.g. logistic regression and/or decision tree) and train it using some labeled training set (subset of the gold standard). Note that you could also export the training and test set as a CSV and import it into RapidMiner or Python to learn a model.

From here on we should track all the matching rules related things we try with the corresponding resulting performance.

## Results

### **Kaggle/DBpedia Players**

**OPTION 1**

Comparators
- Levenshtein Name Comparator
- Exact Birthdate Comparison
- Levenshtein Club Comparison
- Height Comparison

Blocker: First 3 Characters (reduction ratio: 0.9948100584296516) <br/>
Threshold: 0.9 <br/>
Training Accuracy: 97.1429 % (68 out of 70) <br/>
Precision 100% | Recall 94.12% | F1 96.97%


**OPTION 2**

Comparators
- Levenshtein Name Comparator
- Exact Birthdate Comparison
- Levenshtein Club Comparison
- Height Comparison

Blocker: First 1 Characters (reduction ratio: 0.9387295757132906) <br/>
Threshold: 0.9 <br/>
Training Accuracy: 97.1429 % (68 out of 70) <br/>
Precision 100% | Recall 100% | F1 100%


### **Kaggle/DBpedia Clubs**

**OPTION 1**

Comparators
- Club Name Comparator Lvenshtein with Normalization

Blocker: None
Threshold: 0.9 <br/>
Training Accuracy: 82% % (55 out of 67) <br/>
Precision 100% | Recall 88.24% | F1 93.75%


**OPTION 2**

Comparators
- Club Name Comparator Lvenshtein with Normalization
- Player Comparator

Blocker: None
Threshold: 0.9 <br/>
Training Accuracy: 92.5373 % (62 out of 67) <br/>
Precision 100% | Recall 88.24% | F1 93.75%

### **Kaggle/Jokecamp Players**

**OPTION 1**

Comparators
- PlayerNameComparator
- ClubNameComparator
- PlayerHeightComparator

Blocker: FirstLetterOfName
Threshold: 0.9 <br/>
Training Accuracy: ??% % (?? out of ??) <br/>
Precision 100%| Recall 60% | F1 75%

### **Kaggle/Jokecamp Players**

**OPTION 1**

Comparators
- PlayerNameComparator
- ClubNameComparator
- PlayerHeightComparator

Blocker: FirstLetterOfName
Threshold: 0.9 <br/>
Training Accuracy: ??% % (?? out of ??) <br/>
Precision 100%| Recall 60% | F1 75%

### **Kaggle/Jokecamp Players**

**OPTION 1**

Comparators
- PlayerNameComparator
- ClubNameComparator
- PlayerHeightComparator

Blocker: FirstLetterOfName
Threshold: 0.9 <br/>
Training Accuracy: ??% % (?? out of ??) <br/>
Precision 100%| Recall 60% | F1 75%

### **Kaggle/Jokecamp Clubs**

**OPTION 1**

Comparators
- ClubNameComparator (with/without Normalization (doesn't change?!))
- PlayerComparator

Blocker: None
Threshold: 0.9 <br/>
Training Accuracy: ??% % (?? out of ??) <br/>
Precision 100%| Recall 80% | F1 89%

**OPTION 2**

Comparators
- ClubNameComparator (with Normalization/without Normalization (doesn't change?!))

Blocker: None
Threshold: 0.9 <br/>
Training Accuracy: ??% % (?? out of ??) <br/>
Precision 67%| Recall 80% | F1 73%



