## Linear Combination

### Approach: Name (Levenshtein)

----------------------

* **Comparator**: PlayerNameComparatorLevenshtein 
* **Blocker**: StandardRecordBlocker

**Performance**: 

* **Threshold**: 0.7
    * **Precision**: 0.7895
    * **Recall**: 0.6522
    * **F1**: 0.7143

* **Threshold**: 0.8
    * **Precision**: 0.8824
    * **Recall**: 0.6522
    * **F1**: 0.7500

* **Threshold**: 0.9
    * **Precision**: 0.8750
    * **Recall**: 0.6087
    * **F1**: 0.7179

### Approach: Name (Jaccard)

----------------------

* **Comparator**: PlayerNameComparatorTokenizingJaccardSimilarity 
* **Blocker**: StandardRecordBlocker
 
**Performance**: 

* **Threshold**: 0.7 & 0.8 & 0.9
    * **Precision**: 0.9333
    * **Recall**: 0.6087
    * **F1**: 0.7368

### Approach: Birthdate

----------------------

* **Comparator**: PlayerHeightComparator or PlayerBirthDateComparatorDateComparison 
* **Blocker**: StandardRecordBlocker

**Performance**: 
* **Threshold**: 0.8:
    * **Precision**: 0.8824
    * **Recall**: 0.6522
    * **F1**: 0.7500

* **Threshold**: 0.9 & 1.0:
    * **Precision**: 0.9375
    * **Recall**: 0.6522
    * **F1**: 0.7692

### Approach: Height

----------------------

* **Comparator**: PlayerHeightComparator or PlayerBirthDateComparatorDateComparison 
* **Blocker**: StandardRecordBlocker

**Performance**: 
* **Threshold**: 0.8 & 0.9 & 1.0:
    * **Precision**: 0.7857
    * **Recall**: 0.4783
    * **F1**: 0.5946

### Approach: Name & Birthdate

----------------------

* **Comparators**:
    * PlayerNameComparatorLevenshtein 
    * PlayerBirthDateComparatorLevenshtein 
* **Blocker**: StandardRecordBlocker

**Performance**: 

* **Threshold**: 0.8 & 0.9
    * **weights: (0.4 | 0.6) & (0.45 | 0.55)**:
        * **Precision**: 0.9375
        * **Recall**: 0.6522
        * **F1**: 0.7692

----------------------

* **Comparators**:
    * PlayerNameComparatorTokenizingJaccardSimilarity 
    * PlayerBirthDateComparatorLevenshtein 
* **Blocker**: StandardRecordBlocker

**Performance**: 

* **Threshold**: 0.8 & 0.9
    * **weights: (0.4 | 0.6) & (0.45 | 0.55)**:
        * **Precision**: 0.9333
        * **Recall**: 0.6087
        * **F1**: 0.7368

* **Threshold**: 0.5
    * **weights: 0.5 | 0.5**:
        * **Precision**: 0.7895
        * **Recall**: 0.6522
        * **F1**: 0.7143

----------------------

* **Comparators**:
    * PlayerNameComparatorTokenizingJaccardSimilarity 
    * PlayerBirthDateComparatorDateComparison 
* **Blocker**: StandardRecordBlocker

**Performance**: 

* **Threshold**: 0.5
    * **weights: 0.5 & 0.5**:
        * **Precision**: 0.9375
        * **Recall**: 0.6522
        * **F1**: 0.7692

### Approach: Name & Birthdate & Height

----------------------

* **Comparators**:
    * PlayerNameComparatorLevenshtein 
    * PlayerBirthDateComparatorLevenshtein
    * PlayerHeightComparator
* **Blocker**: StandardRecordBlocker
* **Threshold**: 0.9

**Performance**:

* **weights: 0.3 | 0.5 | 0.2**:
    * **Precision**: 0.9167
    * **Recall**: 0.4783
    * **F1**: 0.6286
* **weights: 0.3 | 0.6 | 0.1**:
    * **Precision**: 0.9333
    * **Recall**: 0.6087
    * **F1**: 0.7368

### RESULT
The performance of the matching rule is entirely determined by the birthdate comparison (see section: "Birthdate" and "Name & Birthdate"). Adding further features does not improve the performance (in fact rather decreases it!) at all. 
A more sophisticated approach (= machine learning) has to be tried as the linear combination cannot handle the dominance of the birthdate comparison, although the name comparison offers also a large potential for performance improvement.

## Machine Learning