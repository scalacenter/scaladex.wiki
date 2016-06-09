## Domain

* Project (typelevel/cats)
* Artifact (typelevel/cats-core)
* Release (typelevel/cats-core, version 0.6.0, for scalajs 0.6)

```scala
// https://index.scala-lang.org/api/latest?organization=masseguillaume&name=scalakata2
def latest(reference: Artifact.Reference): Release.Reference

case class FindResult(_1: Pagination, _2: List[Project])
// https://index.scala-lang.org/api/find?query=akka
def find(query: String, start: Page = 0): FindResult
```