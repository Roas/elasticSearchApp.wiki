Search as we know it from Google. Give a result page (SERP), with links to the documents and some description of each hit (-> This will be shown during the presentation on a local host)

1.    What you did and why you choose to do it in your special way.
We used Laravel, PHP, Composer, Python and Elastic Search for this exercise.
We chose the database: _wikidumps_ (the large one, consisting of about 2.8 million pages). 
With Laravel as framework and PHP we created a local server with the search engine ([wikidumps](localhost:8080)). After creating python objects out of the xml objects and uploading these objects with elastic search pip package (PHP took too much memory), we let Elastic Search do the calculations which allowed us to connect the Elastic Search server to our php web-server.  

2.    Examples of what works, and what does not work (very well).
What works? It returns 10 documents and gives three lines of text (changing the last word of the third line in '...' to indicate that there is more text to be viewed once you click on the link). The retrieved documents
What does not work (very well)? #REDIRECT uitleggen

3.    An evaluation of the quality of your work in 3-4 sentences.
    </ol></li>

4.    Clickable links to a live working demo are highly appreciated.
    </ul>[wikidumps](localhost:8080)