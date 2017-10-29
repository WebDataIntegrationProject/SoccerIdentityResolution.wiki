## Gold Standard for Clubs

### Kaggle vs. Transfermarkt data

* **No. of positive examples**: 9
* **No. of negative examples**: 13
 
* **Corner Cases**:
    * **Positive**
        * **Different City Name**, e.g.:
            * Olympique *Lyonnais* = Olympique *Lyon*
            * FC Bayern *München* = FC Bayern *Munich*
        * **Club Name Supplement**, e.g.:
            * Girondins de Bordeaux = *FC* Girondins de Bordeaux
            * Grasshopper Club *Zürich* = Grasshopper Club
            * *CD* Tondela = Tondela
    * **Negative**
        * **"Second" club versions**, e.g.:
            * FC Bayern München *II* != FC Bayern München
            * '1. FC Köln *II* != 1. FC Köln
        * **Youth club versions**, e.g.:
            * Sparta Rotterdam *U19* != Sparta Rotterdam
            * Sevilla FC *Jugend* != Sevilla FC
        * **Same name subparts**, e.g.:
            * *Borussia* Mönchengladbach != *Borussia* Dortmund
            * Hull *City* != Bath *City*  (additionally tricky because City makes up 50% of the name)


DBpedia/Kaggle

Total mappings: 30

Corner Cases total: 20

Positive Corner cases: 15

negative corner cases: 5


## Gold Standard for Players

### Kaggle vs. Transfermarkt data

* **No. of positive examples**: 10
* **No. of negative examples**: 15
 
* **Corner Cases**:
    * **Positive**
        * **Umlauts/Apostrophes**, e.g.:
            * Thomas M*ue*ller = Thomas M*ü*ller
            * Mario G*ó*mez = Mario G*o*mez
        * **Different club membership**, e.g.:
            * Hulk (club: *Porto*) = Hulk (club: *Zenit St. Petersburg*)
    * **Negative**
        * **Same birth date**
        * **Similar / same names**, e.g.:
            * Christiano Ronaldo != Ronaldo
            * Daniel Lopez != Daniel Lopes
            * Thomas Mueller (FC Bayern München) != Thomas Müller (FSC Lohfelden)




