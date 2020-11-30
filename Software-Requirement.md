# Software Requirements 
## Introduction
> This software enables users to make searches through twitter. Users can make research about the topics which they are willing. Software will give us the topic and related keywords usage frequency change through the time. For instance, the topic you are searching  is COVID. The software will search COVID as a main topic and other keywords such as lockdown, vaxxine, trump. The software would show the results at the time dependent graph which you could see the usage frequency depends on the time.
## Project Scope
> Project is prepared as a SWE573 class term project. The search results will not be shown to the public. The main usage will be Covid related posts. There could be other topic items that could be added as updates to the software. The software will be worked as a web application. Project is mainly for learning purposes, not for end users. 
## System Overview
> There will be a web page, where users will login and make their searches. The previous searches will be stored in the system and users  may investigate the results whenever they want. Twitter API’s will be used for searching through the tweets. In order to get more accurate results entity search will be implemented. There will be specific entities for each topic. And they will be added to Twitter API as a keyword filter. Entities will be bound to the tagme site with an API. So it will be changed every topic you enter. 
> The twitter API has some limits, so the related topic streamed for days to make a reliable database. The related search will be made in these saved tweets. 

![Figure-1 Use Case Scenario](https://github.com/seckum/SWE573_skum/blob/master/images/image2.png)

## Use Case Scenario
> Basically the user could able to achieve following functions, Login, Topic Selection & Search, View Search Results, Change Chart Type,  Save the Results, View Previous Results.You can investigate the use case scenario chart (Figure-1),

![Figure-2 User Process Flow](https://github.com/seckum/SWE573_skum/blob/master/images/image5.png)

> The main process flow is assumed as follows (Figure-2). User enters the webpage, then login into his account. Then enters the specific topic which is looking for. Then related entity recommendations appear. These entities will make the research more clear and more relevant tweets will appear.  If the user wants, then changes the entities (keywords). After that search will be conducted. Related results will be shown as graphical distribution. These graphs could be changeable with user desires. Then these results will save the search history of the user.

## **Functional Requirements**

* 1.0.0 Web Framework
* 1.1.0 Login users are able to make their searches, investigate the result of their searches and they should be able to see their previous search results from a web page with different screens.
*  2.0.0-Authentication 
*  2.1.0 Users should have registered the webpage with a specific ID and a password.
* 2.2.0 User authentication should be made with a specific user ID and password.
*  2.3.0 Login & register screen should be able to appear initially.
*  3.0.0-Search & Analyse
*  3.1.0 Search process should be conducted by twitter API’s.
*  3.2.0 Search process should be conducted with enough number of tweets to show reliable data.
* 3.3.0 In order to achieve a certain amount of tweets in the local tweet database, tweets should be fetched regularly.
*  3.4.0 Search process could be done through the local tweet database or it could use twitter stream for instant condition.
*  3.5.0 The topic which is going to be searched should be entered by the user to the specified section.
* 3.6.0 Users should be able to add additional keywords to the specified area where located below the topic search screen. 
* 3.7.0 Search results should be analysed in terms of entity point of view to filter undesirable words such as “the”, “mr.”
* 4.0.0-Search History
*  4.1.0 Every search should be recorded to the history section of the user screen where the user could be able to investigate their previous searches in terms of search time topic and search results.
* 4.2.0 Search results could be downloadable to the computer of the user after the search task was completed and graphs represented at the screen.
* 5.0.0-Result Representation
* 5.1.0 Search results should be represented as a chart graph where the X axis time and Y axis are the most frequent and meaningful words through the tweets at the search result screen of the web framework. 
* 5.2.0Search results graphic types should be optional, users could change the chart graph to bar(histogram) representation where X axis the word(among the most frequent words) and Y axis the number of use at the specified time. 

 ## **Non Functional Requirements**
* 1.1.1 Search should be conducted in at least 1000 tweets from local or instant sources.
* 1.1.2 Users can wait up to five minutes to see the results, process time shouldn’t exceed five minutes.
* 1.1.3 Downloaded previous results should be stored in csv format.
* 1.1.4 At least one topic should be entered from the user side to start the search process. 
* 1.1.5 Users could be able to enter up to three keywords at the search screen. 
* 1.1.6 Search history should be keeped in terms of time, topic and keywords.
## Requirement Goal Model

![Figure-3 Goal Model](https://github.com/seckum/SWE573_skum/blob/master/images/image6.png)

![Figure-4 Search History](https://github.com/seckum/SWE573_skum/blob/master/images/image9.png)

![Figure-5 Graph Usage](https://github.com/seckum/SWE573_skum/blob/master/images/image3.png)

![Figure-6 Correct Keyword](https://github.com/seckum/SWE573_skum/blob/master/images/image1.png)

![Figure-7 Number of Tweets](https://github.com/seckum/SWE573_skum/blob/master/images/image7.png)

![Figure-8 Security](https://github.com/seckum/SWE573_skum/blob/master/images/image8.png)

## System Architecture

![Figure-9  High Level Process Chart](https://github.com/seckum/SWE573_skum/blob/master/images/image4.png)







