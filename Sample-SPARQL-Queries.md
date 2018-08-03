**All graphs and triple count**


`SELECT ?Graph (COUNT(*) AS ?Triples)`

`WHERE {`

 `    GRAPH ?Graph { ?s ?p ?o }`

`}`

`GROUP BY ?Graph`


**All graphs with ".au" and triple count**

`SELECT ?Graph (COUNT(*) AS ?Triples)`

`WHERE {`

 `    GRAPH ?Graph { ?s ?p ?o .FILTER regex(str(?s), ".au") }`

`}`

`GROUP BY ?Graph`

**Count number of triples**


`SELECT (COUNT(*) AS ?Triples)`

`WHERE {`

 `    GRAPH ?Graph { ?s ?p ?o }`

`}`

**Count number of triples with .au**


`SELECT (COUNT(*) AS ?Triples)`

`WHERE {`

 `    GRAPH ?Graph { ?s ?p ?o .FILTER regex(str(?s), ".au") }`

`}`


**Get specific triples**


`SELECT ?g ?s ?p ?o`

`WHERE {`

`GRAPH ?g {?s ?p ?o . } `

`}`

`LIMIT 20`