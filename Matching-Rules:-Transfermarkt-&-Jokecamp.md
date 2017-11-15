# Clubs

**Comparators**: ClubNameComparatorLevenshteinOptimized, ClubPlayerFullComparator

**Blocker**: StandardRecordBlocker

* Precision: 1.0000
* Recall: 0.2000
* F1: 0.3333

# Players
**Comparators**: PlayerNameComparatorLevenshtein, PlayerBirthDateComparatorLevenshtein, PlayerHeightComparator, PlayerPositionComparator

**Blocker**: StandardRecordBlocker(PlayerBlockerByFirstLettersOfName(4))

* Precision: 1.0000
* Recall: 0.2903
* F1: 0.4500