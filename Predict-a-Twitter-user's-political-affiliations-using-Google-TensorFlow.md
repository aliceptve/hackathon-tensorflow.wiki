## Aims of the project

* Collect tweets from Labour and Conservative MPs 
* Train a neural network to recognise differences in the vocabulary used
* Test on an independent subset of the tweets and quantify our prediction accuracy
* Extend to predict a Twitter user's political affiliation based only on their last 200 tweets

## Overall design of project

### Training

* Input: ~100,000 tweets from Labour and Conservative MPs
* Process tweets as sequences of words, words are then indexed to a vocabulary (~45,000 words)
* Each tweet is labelled as 'Labour' or 'Conservative'
* CNN trained to differentiate between the two 'sentiments'

### Application

* Input: Twitter user's handle
* Process: 
    * Download 200 of user's tweets 
    * Apply trained neural network
* Output: Conservative-ness and Labour-ness

## Possible extensions

* Add more party affiliations/'sentiments'
* Include timing/geographic information
* ...
