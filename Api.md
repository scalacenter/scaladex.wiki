## Domain

* Project (typelevel/cats <=> Github Repo)
* Artifact (typelevel/cats-core)
* Release (typelevel/cats-core, version 0.6.0, for scalajs 0.6)

```scala
def latest(reference: Artifact.Reference): Release.Reference
def search(query: String, start: Page = 0): (Pagination, List[Project])
```