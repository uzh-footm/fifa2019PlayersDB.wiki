## Data Sets
For this project we have used two data sets in order to retrieve all the required informations in the appliaction.

- The first data set is https://www.kaggle.com/karangadiya/fifa19 , we used this data set in order to get all the 
  informations about the players such as: name, nationality, team that plays, and all other attributes.

- The second data set is https://www.kaggle.com/sujaypandit/fifa19-player-and-league-dataset , we used this data set in order to get all the informations about the teams and leagues in which they play.

### Cleanup phase
Data sets which we used and also many other data sets have a lot of information, however not all of that informations is needed to be used in order to provide specific services. Therefore, in this phase we cleaned the dataset by removing all the data that we will not be used in this application. This is also done in order to not overload the database with unnecessary information.

- Columns that we removed:
    Special, Real Face, Body Type, Loaned From, Joined, Contract Valid Until, Potential, International Reputation, 
    Weak Foot 
  
### Data Normalization 
Usually datasets have data whose value is not always compatible for using and comparing, so we needed to normalize the data and fit their value or their type to our system. This was done mainly to save a lot of time and lines of code while developing. 

- Actions performed for normalizing the data in the dataset
1. Text transform on cells in column Value using expression grel:value.split(\"€\").
2. Text transform on cells in column Value using expression grel:value.split(\"€\")   
   [0].replace(\"M\",\"000000\").replace(\"K\",\"000\.
3. Text transform on cells in column Value using expression grel:if(value.contains(\".\")==true, 
   value.chomp(\"0\"), value ).replace(\".\",\"\")".
4. Text transform on cells in column Wage using expression grel:value.split(\"€\") 
   [0].replace(\"M\",\"000000\").replace(\"K\",\"000\")\nif(value.contains(\".\")==true, value.chomp(\"0\"), value 
   ).replace(\".\",\"\".
5. Text transform on cells in column Value using expression value.toNumber()
6. Text transform on cells in column Wage using expression value.toNumber()
7. Text transform on cells in column Work Rate using expression grel:value.split(\"/\")[0]
8. Text transform on cells in column Weight using expression grel:value.replace(\"lbs\",\"\")
9. Text transform on cells in column Weight using expression value.toNumber()
10. Text transform on cells in column LS using expression grel:value.split(\"+\")[0]


4 - TABLEVE 

!(image)[file:///Users/lundrimazemi/Desktop/ERD-PlayerDB.png]

5 - DOCKER 