## Aims of the project

* Collect tweets from Labour and Conservative MPs 
* Train a neural network to recognise differences in the vocabulary used
* Test on an independent subset of the tweets and quantify our prediction accuracy
* Possibly extend to predict a Twitter user's affiliation based only on their tweets

## (Potential) overall workflow of project

* Input: Twitter user's handle
* Process: 
    * Download all user's tweets to .csv file
    * Apply trained neural network
* Output: Likelihood of each affiliation + error

> Need to look at some continuous integration/scripting to make this one process/command?

## Possible applications...

Django

https://stackoverflow.com/questions/15959936/how-can-i-run-my-python-script-from-within-a-web-browser-and-process-the-results
