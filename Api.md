```scala
case class GAV(artifactId: String, groupId: String, version: String)
case class Request(groupId: Option[String], artifactId: Option[String])
def search(req: Request): List[GAV]
def latest(req: Request): List[GAV]
// artifact page: `/artifactId/groupId/version`
```

