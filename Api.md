```scala
case class MavenLibrary(artifactId: String, groupId: String, version: String) {
  override def toString: String = "\"" + groupId + "\" % \"" + artifactId + "\" % \"" + version + "\""
}
case class RequestedLibrary(artifact: Option[String], group: Option[String], version: Option[String])

/* All the possible match
* options could be:
*  - do not display the versions
*  - specify scalaVersion
*/
def search(lib: RequestedLibrary, options: Set[String] = Set()): List[Library]


def latestVersion(lib: RequestedLibrary): Option[Library] // None if ambiguous
def dependencies(lib: RequestedLibrary): Option[List[Library]] // None if ambiguous // should take Library? could propose latest version

def url(lib: RequestedLibrary): Option[String] // None if ambiguous
```