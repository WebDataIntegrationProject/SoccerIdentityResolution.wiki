# Gold Standard for Clubs

## Kaggle vs. Transfermarkt data

* **No. of positive examples**: 7
* **No. of negative examples**: 14
 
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

# Gold Standard for Players

