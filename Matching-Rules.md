## Overall
For each approach we are using the data as follows:
* **Training Set**: XML files (e.g. kaggle.xml, transfermarkt.xml)
* **Test Set**: Gold Standard

**Note**: As the XMLs can contain a lot of data, we have to use blocking methods to improve the run time performance. With thousands of example at once in the training set and multiple comparators / models used, the program will run for a very long time. Therefore, a good blocking strategy is important! (see: [Blocking](https://github.com/WebDataIntegrationProject/SoccerIdentityResolution/wiki/Blocking))

## Approaches
### Linear Combination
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


From here on we should track all the matching rules related things we try with the corresponding resulting performance: