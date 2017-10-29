"Give next to a traditional list of results, a timeline in which you indicate how many hits there are over time."

We did not use a very special way of doing this part of the exercise. We already had a counter that keeps track of the amount of hits found in the database, we only had to recall the number. As for time span this is also directly returned together with the query. There are no difficulties in doing this, everything worked well. 

**3 examples to show how it worked.** 

**A common word:** mens

[[images/mens.png]]
  
**A rare word:** sapiens 

[[images/sapiens.png]]

**A long query:** De kat krabt de krullen van de trap  

[[images/kattrap.png]]

Many hits with a long query, which is to be expected with a 'should' statement which accounts for either x OR y OR z.. etc. Especially since there is a stopword 'de' in the query there are instantly thousands of articles being 'relevant' to the query. (This is done with the small database, of course with the larger database there would probably have been over a million hits). ElasticSearch does not take long to find the results (well below a second). 

[Back to Homepage](https://github.com/Roas/elasticSearchApp/wiki)