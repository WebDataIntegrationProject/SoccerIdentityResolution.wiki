## Linear Combination
### 1. Approach
* **Comparators**:
    * PlayerNameComparatorLevenshtein (weight: 0.4)
    * PlayerBirthDateComparatorLevenshtein (weight: 0.6)
* **Blocker**: StandardRecordBlocker
* **Performance**: 
    * **Precision**: 0.9375
    * **Recall**: 0.6522
    * **F1**: 0.7692

### 2. Approach
* **Comparators**:
    * PlayerNameComparatorLevenshtein (weight: 0.3)
    * PlayerBirthDateComparatorLevenshtein (weight: 0.5)
    * PlayerHeightComparator (weight: 0.2)
* **Blocker**: StandardRecordBlocker
* **Performance**: 
    * **Precision**: 0.9167
    * **Recall**: 0.4783
    * **F1**: 0.6286

## Machine Learning