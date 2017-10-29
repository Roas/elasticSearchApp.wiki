[[images/logo_search.png]]

Search as we know it from Google. Give a result page (SERP), with links to the documents and some description of each hit (-> This will be shown during the presentation on a local host)

1.    What you did and why you choose to do it in your special way.

We used Laravel, PHP, Composer, Python and Elastic Search for this exercise.
We chose the database: _wikidumps_ (the large one, consisting of about 2.8 million pages). 
With Laravel as framework and PHP we created a local server with the search engine ([wikidumps](localhost:8080)). After creating python objects out of the xml objects and uploading these objects with elastic search pip package (PHP took too much memory), we let Elastic Search do the calculations which allowed us to connect the Elastic Search server to our php web-server.  

**What works?** It returns 10 documents and gives three lines of text (changing the last word of the third line in '...' to indicate that there is more text to be viewed once you click on the link). The retrieved documents seem to be quit precise to suit the information need. It also returns a vast amount of documents within a few milliseconds. Furthermore we have added the categories below the topic that is retrieved such that the use can decide better if the document has the content that s/he desires. The retrieved results seem to be relevant to the information need as well. Further more, some features with the logo changing together with the retrieval of articles works splendid. 

**What does not work (very well)?** It was hard to make a good selection of articles, since the database was full of #REDIRECT links which were not useful. Furthermore, there are many regular expressions in the text, such as brackets, that indicate links or highlighting. We did not find out how to eliminate this problem. We also did not manage to get the term_vectors (however this is more an issue if we want to generate a **word cloud**). 

[Back to Homepage](https://github.com/Roas/elasticSearchApp/wiki)