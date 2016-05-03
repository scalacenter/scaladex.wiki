```scala
case class GAV(artifactId: String, groupId: String, version: String)

// `/api/search?groupId=x&artifactId=y
def search(groupId: Option[String], artifactId: Option[String]): List[GAV]
// `/api/latest?groupId=x&artifactId=y
def latest(groupId: Option[String], artifactId: Option[String]): List[GAV]

// artifact page: `/artifactId/groupId/version`
// HTTP GET
// /api/search?artifactId=akka
// /api/latest?groupId=typesafe&artifactId=akka
```

