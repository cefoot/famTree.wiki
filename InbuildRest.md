@See https://spring.io/guides/gs/accessing-neo4j-data-rest/

`$ curl http://localhost:8080/people`
`{`
  `"_links" : {`
    `"self" : {`
      `"href" : "http://localhost:8080/people{?page,size,sort}",`
      `"templated" : true`
    `}`
  `},`
  `"page" : {`
    `"size" : 20,`
    `"totalElements" : 0,`
    `"totalPages" : 0,`
    `"number" : 0`
  `}`
`}`