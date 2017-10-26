[[images/logo_search_advanced.png]]

Advanced search. Let a user be able to search in several fields, also in several fields simultaneously. Queries like "return articles with a title about XXX and which are about YYY in the period ZZZ" should be possible. 

The page for each point should contain, all rather briefly,

1.    What you did and why you choose to do it in your special way.
We chose to do this for the title field and text field. Each field can be searched in separately or both fields can be searched in the same time. This can be done by clicking a hyperlink which says advanced search (above the standard search field). These were the only fields which had our interest in the page. We had more meta data, but this was mostly about contributors and ids which didn't seem important to search for for us. We have thought about a search for contributors, but every page only had information about one contributor. Since wikipedia has a lot of contributors for every page this is something we did not include.

2.    Examples of what works, and what does not work (very well).
We had a little trouble figuring out how we had to do the boolean search in a proper way. We did not agree on the way the OR query behaved and we needed all values. In the end we solved this by writing 3 different queries and depending on the input the controller gets from the view, we anticipate. We either do only title, only text or both. The way this works can be found in [app/Http/Controllers/AdvancedSearchController.php](http://asticsearchapp/blob/master/app/Http/Controllers/AdvancedSearchController.php) in a function called result().

3.    An evaluation of the quality of your work in 3-4 sentences.
We think from a software engineering perspective that we could have done a better job on the result() function. Now the function is very static and long. When we started we tried to only edit the 'must' part of the query to keep the code short and clean. This kept not working and annoying us which is why we in the end chose to do it in a way which works for sure.