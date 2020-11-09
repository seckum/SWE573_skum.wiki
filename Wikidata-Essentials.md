# SWE573 HW-1 Wikidata Research

Wikidata is created by the volunteers. People around the world make contribution to system.

Simply we can say data version of wikipedia. You can also make the contribution by adding new information to the system. Wikidata is focusing on data structuring. *There was quick tutorial in the page  I also looked on it, it was mentioned about how editing the or how we can adding the ddata to the system.* 

When we are adding new information we should be careful about belowed terms.
- **Labels** : They should be short as possible and except from some special cases it shouldn't start with capital letter. By the way it doesn't need to be unique. For example when we enter the data bout the Earth, we should labe it Earth not The planet Earth or The Earth. It should be exact and shortest as possible.
- **Description**: Differantiate labels with adding on new details. It shouldn't be more than two-three words.
- **Aliases** : Similar meanings of label, for example if the label is Earth this could be world.
Data is stored at wikidatabases with special format, every item has Q adress and follows a number. Items are described with additional things such as property and value. Porperty and value has different Q adresses but they are related with the statements (Items). 

| Item | Property | Value|
| --- | --- | --- |
|Adam Smith| Economist | Economy Theory |
|Q36| Q568 | Q4509 |

Data can be retrieved from internal tools wikidata or API. SPARQL was used in the wikidata database. Queries can be done from [following adress](https://query.wikidata.org/);
Also you make quaries with using APIs of wikidata.You can reach API guides from [here](https://www.wikidata.org/wiki/Wikidata:Data_access) [here](https://www.mediawiki.org/wiki/API:Main_page)
API can be reached from following URL: **https://wikidata.org/w/api.php**

I controlled a few API's and how they are worked, there was a library which includes the basic web applications which using Wikidata APIs.
I didn't worked with APIs before so I just watch some videos who used the APIs. 
