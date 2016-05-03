```scala
case class RequestedLibrary(artifact: Option[String], group: Option[String], version: Option[String])

def getLibraries(lib: RequestedLibrary): List[Library] // all the possible match
def latestVersion(lib: RequestedLibrary): Option[Library] // None if ambiguous
def dependencies(lib: RequestedLibrary): Option[List[Library]] // None if ambiguous // should take Library? could propose latest version

def url(lib: RequestedLibrary): Option[String] // None if ambiguous
```