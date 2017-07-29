## Natural language processing output

Here, we are going to summarize a text file using the Technics learned.

Input of the project is one text file. Use the simple approach below to summarize a text file:

Read the file

Remove all the words like “am is are the a ….” Which does not have meaning using stopwords in NLTK

Using Lemmatization, apply lemmatization on the remaining words

Using POS, remove all the verbs

Calculate the word frequency of the remining words

Choose top five words that has been repeated most

Go through the original text that you had in the file

Find all the sentences with those most repeated words

Extract those sentences and concatenate

Enjoy the summarization

![](https://github.com/ChanikyaMerugu/CS5590-Python/blob/master/LAB7/Documentation/123.JPG)