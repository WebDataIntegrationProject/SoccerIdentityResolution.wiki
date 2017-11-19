* **Corner Cases**:
    * **Positive**
        * **Different City Name**, e.g.:
            * Olympique *Lyonnais* = Olympique *Lyon*
            * FC Bayern *München* = FC Bayern *Munich*
            * FC *Cologne* = 1. FC *Köln*
            * Hamburg = Hamburger SV
        * **Club Name Supplement**, e.g.:
            * Girondins de Bordeaux = *FC* Girondins de Bordeaux
            * Grasshopper Club *Zürich* = Grasshopper Club
            * *CD* Tondela = Tondela
        * **Abbreviations**, e.g.:
            * Borussia *M.Gladbach* = Borussia *Mönchengladbach*
            * *PSG* = *Paris Saint-Germain*
        * **Special Characters/Accents**, e.g.:
            * *Atletico* = *Atlético* Madrid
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
        * **Same city, different clubs**, e.g.:
            * Real *Madrid* != Atlético *Madrid*
        * **Name of one club included in name of another**, e.g.:
            * *Arsenal* Tula != *Arsenal* (London!)
<br/>
In the following we note some statistics of our gold standards for clubs:<br/><br/>

### Initial gold standard size (20):

**DBpedia/Kaggle**
* Mappings Total: 33
* Positive: 27
* Negative: 6
* Corner Cases Total: 15
* Positive Corner Cases: 9
* Negative Corner Cases: 6

**Kaggle/Transfermarkt**
* Mappings Total: 22
* Positive: 9
* Negative: 12
* Corner Cases Total: 17
* Positive Corner Cases: 7
* Negative Corner Cases: 10

**TransferMarkt/Jokecamp**
* Mappings Total: 38
* Positive: 9
* Negative: 29
* Corner Cases Total: 38
* Positive Corner Cases: 9
* Negative Corner Cases: 29

### Extended gold standard size (>50):

**Kaggle/Transfermarkt**
* Mappings Total: 58
* Positive: 28
* Negative: 30
* Corner Cases Total: 40
* Positive Corner Cases: 18
* Negative Corner Cases: 22

<br/>

**Kaggle/DBpedia**
* Mappings Total: 103
* Positive: 55
* Negative: 48
* Corner Cases Total: 26
* Positive Corner Cases: 12
* Negative Corner Cases: 14

<br/>

**JokeCamp/Kaggle**
* Mappings Total: 52
* Positive: 26
* Negative: 26
* Corner Cases Total: 28
* Positive Corner Cases: 20
* Negative Corner Cases: 8

### **Extended gold standard size (>100):

**Kaggle/Transfermarkt**
* Mappings Total: 103
* Positive: 51
* Negative: 52
* Corner Cases Total: 55
* Positive Corner Cases: 32
* Negative Corner Cases: 23

**DBpedia/Jokecamp**
* Mappings Total: 100
* Positive: 40
* Negative: 60
* Corner Cases Total: 35
* Positive Corner Cases: 19
* Negative Corner Cases: 16

## Gold Standard for Players

* **Corner Cases**:
    * **Positive**
        * **Umlauts/Apostrophes**, e.g.:
            * Thomas M*ue*ller = Thomas M*ü*ller
            * Mario G*ó*mez = Mario G*o*mez
            * Joao Pedro Galvao = João Pedro
        * **Different club membership**, e.g.:
            * Hulk (club: *Porto*) = Hulk (club: *Zenit St. Petersburg*)
        * **Missing Names**, e.g.:
            * Ivanildo Cassamá = Ivanildo
            * Abdoul Karim Yoda = Yoda
            * Eric Choupo-Moting = Eric Maxim Choupo-Moting
        * **"Dirty" Names**, e.g.:
            * Raffael (footballer) = Raffael Caetano de Araújo
        * **Missing bars**, e.g.:
            *Klaas Jan Huntelaar = Klaas-Jan Huntelaar
    * **Negative**
        * **Same birth date**
        * **Similar / same names**, e.g.:
            * Christiano Ronaldo != Ronaldo
            * Daniel Lopez != Daniel Lopes
            * Thomas Mueller (FC Bayern München) != Thomas Müller (FSC Lohfelden)

<br/>
In the following we note some statistics of our gold standards for players:<br/><br/>

### Initial gold standard size (20):

**DBpedia/Kaggle**
* Mappings Total: 35
* Positive: 20
* Negative: 15
* Corner Cases Total: 12
* Positive Corner Cases: 5
* Negative Corner Cases: 7

<!-- **TransferMarkt/Jokecamp**
* Mappings Total: 27
* Positive: 8
* Negative: 19 -->

**Kaggle/Transfermarkt**
* Mappings Total: 25
* Positive: 10
* Negative: 15
* Corner Cases Total: 19 (or 24)
* Positive Corner Cases: 5 (if we also count as corner case that the player is in a different club then it's 10)
* Negative Corner Cases: 14 

### **Extended gold standard size (>50):
**Kaggle/Transfermarkt**
* Mappings Total: 56
* Positive: 23
* Negative: 33
* Corner Cases Total: 37 (or 47)
* Positive Corner Cases: 8 (if we also count as corner case that the player is in a different club then it's 18)
* Negative Corner Cases: 29

<br/>

**DBpedia/Kaggle**
* Mappings Total: 114
* Positive: 59
* Negative: 55
* Corner Cases Total: 45
* Positive Corner Cases: 29
* Negative Corner Cases: 16

<br/>

**JokeCamp/Kaggle**
* Mappings Total: 50
* Positive: 25
* Negative: 25
* Corner Cases Total: 35
* Positive Corner Cases: 20
* Negative Corner Cases: 15

### **Extended gold standard size (>100):
**Kaggle/Transfermarkt**
* Mappings Total: 101
* Positive: 40
* Negative: 61
* Corner Cases Total: 48 (or 56)
* Positive Corner Cases: 15 (if we also count as corner case that the player is in a different club then it's 23)
* Negative Corner Cases: 33

**Dbpedia/Jokecamp**
* Mappings Total: 100
* Positive: 50
* Negative: 50
* Corner Cases Total: 53
* Positive Corner Cases: 31
* Negative Corner Cases: 22