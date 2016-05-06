```scala
case class Result(total: Long, libs: List[GAV]) // Int?
case class GAV(groupId: String, artifactId: String, version: String)

// HTTP GET `/api/search?groupId=x&artifactId=y&start_pos=10`
// max 10 results per request
def search(groupId: Option[String], artifactId: Option[String]): Result
// `/api/latest?groupId=x&artifactId=y`
def latest(groupId: Option[String], artifactId: Option[String]): Result

// Example:
// /api/search?artifactId=akka
// /api/latest?groupId=typesafe&artifactId=akka

// url of artifact page: `/artifactId/groupId/version`
```

