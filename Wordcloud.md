Do one of the following:

1    Represent the hits of a query with a wordcloud of 25-50 informative words. The wordcloud should somehow summarise what the collection has to say about the query. You may think of these words as words that you could add to the query in order to improve recall (blind relevance feedback/query expansion).

1.    What you did and why you choose to do it in your special way.
We had a lot of trouble doing this one and in the end we did unfortunately not succeed. As we would need 

2.    Examples of what works, and what does not work (very well).

3.    An evaluation of the quality of your work in 3-4 sentences.
    </ol></li>

4.    Clickable links to a live working demo are highly appreciated.
    </ul>

array:5 [▼
  "took" => 3
  "timed_out" => false
  "_shards" => array:5 [▼
    "total" => 10
    "successful" => 5
    "skipped" => 0
    "failed" => 5
    "failures" => array:1 [▼
      0 => array:4 [▼
        "shard" => 0
        "index" => "wikipedia"
        "node" => "1jwN_SyeTH2DwhsKlHT6EQ"
        "reason" => array:2 [▼
          "type" => "illegal_argument_exception"
          "reason" => "Fielddata is disabled on text fields by default. Set fielddata=true on [text] in order to load fielddata in memory by uninverting the inverted index. Note that  ▶"
        ]
      ]
    ]
  ]
  "hits" => array:3 [▼
    "total" => 0
    "max_score" => null
    "hits" => []
  ]
  "aggregations" => array:1 [▼
    "tagcloud" => array:3 [▼
      "doc_count_error_upper_bound" => 0
      "sum_other_doc_count" => 0
      "buckets" => []
    ]
  ]
]

[Back to Homepage](https://github.com/Roas/elasticSearchApp/wiki)