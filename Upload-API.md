# Request

* `id` `String` - a unique id that represents the individual.
* `isPublic` `boolean` - whether to include this individual's data in aggregate queries.
             This does not prevent the data to be queried by the individual's id.
* `filePath` [`Path`](http://docs.oracle.com/javase/7/docs/api/java/nio/file/Path.html)  - the path to the file on the local filesystem where the data is stored.
* `progressCallback` [`Callable`] **TODO**

# Response
[`Future`](http://docs.oracle.com/javase/7/docs/api/java/util/concurrent/Future.html) - a Future that completes when the individual is fully inserted into the variant store, and is ready to be queried.