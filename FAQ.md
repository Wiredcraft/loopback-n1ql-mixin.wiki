- TypeError: First argument needs to be a ViewQuery, SpatialQuery or N1qlQuery.

  Update package.json as following:
  ```json
  "resolutions": {
    "loopback-connector-couchbase5/**/couchbase": "^2.6.4"
  }
  ```
  The root clause is couchbase lib issue. "2.6.4" is good.
