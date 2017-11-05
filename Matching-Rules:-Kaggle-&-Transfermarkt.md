## Linear Combination

### Approach: Name
* **Comparator**: PlayerNameComparatorLevenshtein (weight: 1.0)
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

### Approach: Birthdate
* **Comparator**: PlayerHeightComparator or PlayerBirthDateComparatorDateComparison (weight: 1.0)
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
* **Comparator**: PlayerHeightComparator or PlayerBirthDateComparatorDateComparison (weight: 1.0)
* **Blocker**: StandardRecordBlocker

**Performance**: 
* **Threshold**: 0.8 & 0.9 & 1.0:
    * **Precision**: 0.7857
    * **Recall**: 0.4783
    * **F1**: 0.5946

### Approach: Name & Birthdate
* **Comparators**:
    * PlayerNameComparatorLevenshtein (weight: 0.4)
    * PlayerBirthDateComparatorLevenshtein (weight: 0.6)
* **Blocker**: StandardRecordBlocker

**Performance**: 

* **Threshold**: 0.8
    * **weights: (0.4 | 0.6) & (0.45 | 0.55)**:
        * **Precision**: 0.9375
        * **Recall**: 0.6522
        * **F1**: 0.7692

* **Threshold**: 0.9
    * **weights: (0.4 | 0.6) & (0.45 | 0.55)**:
        * **Precision**: 0.9375
        * **Recall**: 0.6522
        * **F1**: 0.7692



### Approach: Name & Birthdate & Height
* **Comparators**:
    * PlayerNameComparatorLevenshtein (weight: 0.3)
    * PlayerBirthDateComparatorLevenshtein (weight: 0.5)
    * PlayerHeightComparator (weight: 0.2)
* **Blocker**: StandardRecordBlocker
* **Threshold**: 0.9

**Performance**: 

1. **weights: 0.3 | 0.5 | 0.2**:
    * **Precision**: 0.9167
    * **Recall**: 0.4783
    * **F1**: 0.6286
2. **weights: 0.3 | 0.6 | 0.1**:
    * **Precision**: 0.9333
    * **Recall**: 0.6087
    * **F1**: 0.7368

## Machine Learning