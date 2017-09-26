Some handy snippets for Elasticsearch:


### Get All data from an index
```
GET /gingerbread/_search
```

### Get Data from multiple indices
```
GET /gingerbread,gingerbread-v2/_search
```


### Search for particular words in a field
```json
GET /gingerbread/posts/_search
{
  "query": {
    "match": {
      "body": "hello"
    }
  }
}
```

### Search for word in multiple fields
```json
GET /gingerbread/posts/_search
{
  "query": {
    "multi_match": {
      "query": "hello",
      "fields": [ "body", "subject" ]
    }
  }
}
```

### Search specific phrase
```json
GET /gingerbread/posts/_search
{
  "query": {
    "match_phrase": {
      "body": "hello world"
    }
  }
}
```

### Highlight search results
returns phrase or word wrapped in `<em></em>`
```json
GET /gingerbread/posts/_search
{
  "query": {
    "match_phrase": {
      "body": "hello world"
    }
  },
  "highlight": {
    "fields": { "body": {} }
  }
}
```

### Filter searches
```json
GET /gingerbread/posts/_search
{
  "query": {
    "bool": {
      "must": {
        "match": {
          "body": "hello"
        }
      },
      "filter": {
        "range": {
          "date": { "gte": "2017-01-01" }
        }
      }
    }
  }
}

```

### Sort searches
sorts by most recent first rather than by relevance score
```json
GET gingerbread/posts/_search
{
  "query": {
    "match": {
      "body": "hello"
    }
  },
  "sort": {
    "date": { "order": "desc" }
  }
}
```

### Multi Sort
First orders by `date` and if date fields are the same orders by `_score`
```json
GET gingerbread/posts/_search
{
  "query": {
    "match": {
      "body": "hello"
    }
  },
  "sort": [
    { "date": { "order": "desc" } },
    { "_score": { "order": "desc" } }
  ]
}
```

## Aggregations

### Group documents by term
e.g. unique users

```json
GET /gingerbread/posts/_search
{
  "aggs": {
    "unique_users": {
      "terms": { "field": "username" }
    }
  }
}
```
returns users in buckets like:
```json
"aggregations": {
    "unique _users": {
      "doc_count_error_upper_bound": 81,
      "sum_other_doc_count": 21953,
      "buckets": [
        {
          "key": "maisie-:o)",
          "doc_count": 383
        },
        {
          "key": "daffodils-and-sheep",
          "doc_count": 314
        },
        {
          "key": "louisemc",
          "doc_count": 239
        },
        {
          "key": "pocoyo",
          "doc_count": 196
        },
        {
          "key": "andyin",
          "doc_count": 186
        },
        {
          "key": "markthecarpenter",
          "doc_count": 170
        },
        {
          "key": "gingerbread-sitara",
          "doc_count": 163
        },
        {
          "key": "lovejoy72",
          "doc_count": 153
        },
        {
          "key": "titch!",
          "doc_count": 150
        },
        {
          "key": "gingerbreadsuzanne",
          "doc_count": 136
        }
      ]
    }
  }
```

### Add query to aggregate
make the aggregation more specific
```json
GET /gingerbread/posts/_search
{
  "query": {
    "match": {
      "visible": true
    }
  },
  "aggs": {
    "unique_users": {
      "terms": { "field": "username" }
    }
  }
}
```

### Sub Aggregate results
e.g. divide the forum up into years, get unique users at that time
```json
GET /gingerbread/posts/_search
{
  "aggs": {
    "forum_time_period": {
      "date_histogram": {
        "field": "date",
        "interval": "year"
      },
      "aggs": {
        "users_at_time": {
          "terms": { "field": "username" }
        }
      }
    }
  }
}
```