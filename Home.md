## Data Sets
For this project we have used two data sets in order to retrieve all the required informations in the appliaction.

- The first data set is https://www.kaggle.com/karangadiya/fifa19 , we used this data set in order to get all the 
  informations about the players such as: name, nationality, team that plays, and all other attributes.

- The second data set is https://www.kaggle.com/sujaypandit/fifa19-player-and-league-dataset , we used this data set in order to get all the informations about the teams and leagues in which they play.

### Cleanup phase
Usually datasets have data whose value is not always compatible for using and comparing, so we needed to clean the data and fit their value or their type to our system. Data sets which we used and also many other data sets have a lot of information, however not all of that informations is needed to be used in order to provide specific services. Therefore, in this phase we cleaned the dataset by removing all the data that we will not be used in this application. This is also done in order to not overload the database with unnecessary information. This was done mainly to save a lot of time and lines of code while developing. 

- Columns that we removed:
    Special, Real Face, Body Type, Loaned From, Joined, Contract Valid Until, Potential, International Reputation,Weak Foot 
  Apart from removing columns we cleaned also some of the data in existing columns such as removing money signs, letter M with 000000 in order to have as an number data type, lbs for weight, and many other steps which can be found in the description of the linked file [Clean data Steps](https://file.io/hOaq4kNz)

### Data Normalization 
Database normalization is the process of structuring a relational database in accordance with a series of so-called normal forms in order to reduce data redundancy and improve data integrity
* 1st Normal Form

    There are two values at work rate for each player for example High/Medium, so we decided to remove one of the value

* 2nd Form 

    Flag not a function of player, so we create another table with nationality which flag is a function of         nationality

    Club Logo not a function of a player, so we create another table with "club" which club logo is a function of club

### Entity Relationship Diagram Table 

![](https://i.imgur.com/FP459jb.png)
