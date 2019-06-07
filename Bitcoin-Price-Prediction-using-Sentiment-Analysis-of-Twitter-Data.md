This repository includes the data of the Master Thesis "Bitcoin Price Prediction using Sentiment Analysis of Twitter Data".

It contains all collected tweets in the form of .bak files, which can be restored on any MS SQL Server 2007 or higher. In addition to the R source code files, the reader will find the .RData files with a snapshot of all variables during execution. The results have been summarized in Excel, and all ANOVA results are available as plain text files. Further, the LATEX template was uploaded as well as all the corresponding files for the compilation of this thesis.

### Table of Contents:
* [000 - Literature research](https://github.com/hupseb/BTCPredictionWithTweets/tree/master/000%20-%20Literature%20research): Contains the online sources as pdf files.
* [008 - Bitfinex Orderbook](https://github.com/hupseb/BTCPredictionWithTweets/tree/master/008%20-%20Bitfinex%20Orderbook): Contains the daily opening, high, low, and closing (OHLC) prices for Bitcoin of the exchange market Bitfinex.
* [009 - Mining bitcoin tweets - Full Archive API](https://github.com/hupseb/BTCPredictionWithTweets/tree/master/009%20-%20Mining%20bitcoin%20tweets%20-%20Full%20Archive%20API): Contains the R code to collect tweets from the Full Archive API of Twitter.
* [010 - Mining bitcoin tweets - Public Search API](https://github.com/hupseb/BTCPredictionWithTweets/tree/master/010%20-%20Mining%20bitcoin%20tweets%20-%20Public%20Search%20API): Contains the R code to collect tweets from the Standard Search API of Twitter.
* [011 - Figure Eight results](https://github.com/hupseb/BTCPredictionWithTweets/tree/master/011%20-%20Figure%20Eight%20results): Contains the result of the Figure Eight survey.
* [012 - Sentiment Analysis SentimentR](https://github.com/hupseb/BTCPredictionWithTweets/tree/master/012%20-%20Sentiment%20Analysis%20SentimentR): Contains the R source code for analyzing the sentiment of Bitcoin related tweets. 
* [020 - Correlation - Figure Eight](https://github.com/hupseb/BTCPredictionWithTweets/tree/master/020%20-%20Correlation%20-%20Figure%20Eight): Contains the R source code for analyzing the correlation between the survey and the daily Bitcoin price.
* [021 - Correlation - SentimentR](https://github.com/hupseb/BTCPredictionWithTweets/tree/master/021%20-%20Correlation%20-%20SentimentR): Contains the R source code for analyzing the correlation between the lexicon-based sentiment results and the daily Bitcoin price.
* [050 - Sentiment Analysis ML](https://github.com/hupseb/BTCPredictionWithTweets/tree/master/050%20-%20Sentiment%20Analysis%20ML): Contains the R source code for analyzing the sentiment with machine learning based on the Figure Eight survey.
* [055 - ARIMAX model](https://github.com/hupseb/BTCPredictionWithTweets/tree/master/055%20-%20ARIMAX%20model): Contains the R source code to forecast the Bitcoin price for the next day.
* [060 - Presentation](https://github.com/hupseb/BTCPredictionWithTweets/tree/master/060%20-%20Presentation): Contains the final presentation for the colloquium.
* [070 - Master Thesis](https://github.com/hupseb/BTCPredictionWithTweets/tree/master/070%20-%20Master%20Thesis): Contains the Master Thesis incl. LaTeX files.
* [970 - SQL](https://github.com/hupseb/BTCPredictionWithTweets/tree/master/970%20-%20SQL): Contains the SQL Server database files incl. all collected Bitcoin tweets and spam filters.